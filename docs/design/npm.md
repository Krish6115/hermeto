# npm

This document describes the npm backend as implemented in Hermeto. It is a
retrospective of the implementation, rather than a proposal for new behavior.
For commands and a complete build example, see the [npm usage guide](../npm.md).

## Overview

npm manages JavaScript packages declared in `package.json`. Developers use npm
to resolve version ranges and write the resulting dependency tree to a lockfile.
Hermeto consumes that tree, downloads its artifacts, and prepares project files
for an offline install. It does not run npm during prefetch.

The developer is responsible for updating and committing the lockfile, typically
with `npm install`. The build environment supplies Node.js and npm; Hermeto does
not fetch either toolchain for this backend.

## Inputs and scope

Each `npm` request points to a project directory beneath the source root. The
backend selects `npm-shrinkwrap.json` before `package-lock.json` when both exist.
Both use the same parser. Only `lockfileVersion` 2 and 3 are accepted.

The selected project must not contain a `node_modules` directory. Prefetch works
from the committed dependency description, rather than an existing installation.
The root manifest and the manifests of retained workspaces are needed to prepare
the offline build. Paths are accessed through `RootedPath` so local dependencies
and workspace manifests remain inside the source root.

The lockfile's `packages` map supplies package locations, names, versions,
resolved sources, integrity values, and development/bundling flags. The empty
path represents the root package. Link entries identify workspace targets but
are not emitted as separate packages. If a dependency has no explicit name, its
name is derived from its installation path, including its scope.

## Fetching content

`_resolve_npm` reads the lockfile and keeps an original copy for SBOM generation.
A separate copy is rewritten for the build. This separation prevents local
download paths from replacing source provenance in the SBOM.

Dependencies are classified by their resolved source:

| Source | Prefetch behavior |
| --- | --- |
| npm or Yarn registry | Download the locked tarball URL. |
| Other remote tarball | Download the locked URL; require an integrity value. |
| Git | Clone the locked reference and package the checkout as an archive. |
| Local `file:` dependency or workspace | Use the source tree; do not download it. |
| Bundled dependency | Report it, but obtain its content through the containing archive. |

Registry recognition uses the hostnames `registry.npmjs.org` and
`registry.yarnpkg.com`. Other tarball hosts follow the remote-tarball path.
`github:`, `gitlab:`, and `bitbucket:` shorthand sources are normalized before
classification. Git sources need a reference in their resolved URL.

Registry tarballs are stored in `deps/npm/` using the package name and version;
scoped names are flattened for the filename. Other remote tarballs use an
`external-<name>` directory and a filename containing the checksum algorithm and
digest. Git archives use the shared JavaScript Git helper. The download mapping
is keyed by resolved URL, so repeated uses of that URL share a download within
one project resolution.

HTTP downloads use Hermeto's asynchronous download helper and configured
concurrency limit. The backend does not invoke `npm install` or lifecycle hooks
to fetch dependencies. Git packaging likewise uses Hermeto's archive helper,
not npm's package preparation commands. Packages requiring generated content
must arrange for that content to be available when the offline build runs.

### Integrity and proxies

For downloaded tarballs, the lockfile's SRI `integrity` value is converted to a
`ChecksumInfo` and checked after download. A mismatch fails the request.
Registry packages without integrity are accepted with a warning and marked in
the SBOM with the lockfile containing the missing hash. Other remote tarballs
without integrity are rejected with `MissingChecksum`.

Git dependencies are identified by their reference. An integrity value left on
a Git entry by npm is cleared in the rewritten lockfile: Hermeto's archive is
not byte-identical to the archive npm originally hashed.

The `npm.proxy_url` setting redirects recognized registry downloads through an
artifact proxy. Optional login/password settings provide Basic authentication
for those requests. Other remote downloads are handled separately without that
proxy authentication. Proxy use is recorded as an SBOM external reference;
registry package identity remains based on the package name and version.

## Workspace selection

Without a `workspaces` filter, all parsed packages are retained. A filter accepts
workspace directory paths recorded in the lockfile, not package names. Unknown
paths and an empty selection are rejected.

The filtered package set is the dependency closure of the root project and the
selected workspaces. The traversal includes their development, optional, peer,
and regular dependencies. For transitive external packages it follows regular,
optional, and peer dependencies, but not their development dependencies.

Dependency lookup starts at the requesting package's location and walks its
ancestor directories for `node_modules/<name>`. Workspace links are followed to
their targets. Reached workspaces are retained even when they were not explicitly
selected, and their manifests are included in the rewrite.

The full lockfile is preserved. Only the retained package set is downloaded and
rewritten, so the subsequent install must use the same workspace selection and
`--include-workspace-root`. An unrestricted install may try to fetch excluded
packages and fail offline.

## Preparing the offline build

The backend returns `ProjectFile` templates for the selected lockfile, root
manifest, and retained workspace manifests. `fetch-deps` records these templates;
`inject-files` writes them using the output path chosen for the build environment.

The lockfile rewrite replaces remote `resolved` locations with
`file://${output_dir}/deps/npm/...` paths. Existing local sources remain local.
Git and remote URL dependency specifications are replaced with empty strings
in both the manifests and the retained lockfile package records. Registry
version specifications, `npm:` aliases, and `file:` specifications are preserved.
This lets npm install the downloaded artifacts from the rewritten lockfile.

No npm-specific environment variables are currently generated. The build mounts
the downloaded files at the injected output path and runs npm offline. For
workspace filtering, for example:

```shell
npm ci -w packages/client --include-workspace-root --offline
```

Installation and application build scripts run in the build phase, outside
prefetch. Network isolation remains a responsibility of the build environment.

## SBOM representation

The root package and retained dependencies become npm components. PURLs use
lowercase package names and the versions recorded in the lockfile.

| Source | PURL source information |
| --- | --- |
| Registry or bundled package | Name and version; bundled status is a separate property. |
| Git | `vcs_url` containing the repository URL and locked reference. |
| Local package, including the root and workspaces | Source repository `vcs_url` and repository-relative subpath. |
| Other remote tarball | `download_url`, plus the checksum derived from integrity when present. |

In permissive mode, a local package outside a Git repository can omit the VCS
qualifier. Strict mode rejects that situation. Development and bundled flags,
missing hashes, and registry proxy references are passed to the common SBOM
models. A backend annotation associates the components with npm.

## Implementation and history

The implementation is split into three main modules:

- [`project.py`](../../hermeto/core/package_managers/javascript/npm/project.py)
  parses lockfiles, selects workspaces, and derives component identities.
- [`resolver.py`](../../hermeto/core/package_managers/javascript/npm/resolver.py)
  downloads artifacts and creates rewritten project-file templates.
- [`main.py`](../../hermeto/core/package_managers/javascript/npm/main.py)
  processes request entries and assembles the common output models.

The original backend was introduced under the Cachi2 name. Its history records
several decisions that remain relevant to maintenance:

- [Initial downloading support](https://github.com/hermetoproject/hermeto/commit/52b0b18e)
  established fetching artifacts directly rather than using npm to install them.
- [Local-path rewriting](https://github.com/hermetoproject/hermeto/commit/0804f2cb)
  prepared manifests and lockfiles for offline consumption.
- [Removal of lockfile v1](https://github.com/hermetoproject/hermeto/commit/deba919f)
  left versions 2 and 3 as the supported formats.
- [Missing-hash reporting](https://github.com/hermetoproject/hermeto/commit/c9aa9522)
  made absent registry integrity visible in the SBOM.
- [Workspace focus](https://github.com/hermetoproject/hermeto/pull/1819)
  added dependency-closure filtering without discarding the original lockfile.

Unit tests live in `tests/unit/package_managers/javascript/npm/`; offline build
scenarios live in `tests/integration/npm/`. Changes to fetching or rewriting
should preserve both the original source identity in the SBOM and npm's ability
to install the resulting project with networking disabled.
