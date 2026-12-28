# Publishing the package

The [GitHub release](https://github.com/MohamedO6/pullflight/releases/latest)
provides the wheel, source distribution and npm archive. The package is
on [npm](https://www.npmjs.com/package/pullflight) and
[PyPI](https://pypi.org/project/pullflight/).

## PyPI

Use [PyPI trusted publishing](https://docs.pypi.org/trusted-publishers/creating-a-project-through-oidc/).
The publisher on PyPI uses these settings:

| Setting | Value |
| --- | --- |
| Owner | MohamedO6 |
| Repository | pullflight |
| Workflow | publish.yml |
| Environment | pypi |

## npm

[npm trusted publishing](https://docs.npmjs.com/trusted-publishers/) is linked with
the same owner, repository and workflow, and environment `npm`. No token is stored.
A new version can take a few minutes to appear.

## Publish a release

1. Publish the GitHub release with its wheel, source distribution and npm archive.
2. In the [Actions tab](https://github.com/MohamedO6/pullflight/actions), run
   **Publish existing release** on main with the release tag, once with registry
   `pypi` and once with `npm`.
3. Install the new version from both registries in an empty folder and run
   `pullflight --version`.

The workflow publishes the files already in the release. It does not rebuild them and
never runs on a push. A published version number cannot be reused.
