# Want to contribute?

Great! That's why this is an open source project. We use this project in our infrastructure at Uber, and we hope that it's useful to others as well.

Before you get started, here are some suggestions:

 - Check open issues for what you want.
 - If there is an open issue, comment on it. Otherwise open an issue describing your bug or feature with use cases.
 - Before undertaking a major change, please discuss this on the issue. We'd hate to see you spend a lot of time working on something that conflicts with other goals or requirements that might not be obvious.

The following steps apply only to authorized repository collaborators. For bug reports or feature requests, use [GitHub Issues](https://github.com/wandb/react-vis/issues).

 - Write code to fix the problem, then open a pull request with tests and documentation.
 - The pull requests gets reviewed and then merged assuming there are no problems.
 - A new release version gets cut.
 
## Hints

Want to make sure your PR gets a speedy review and a quick merge? Here are some tips:

- Add Tests
- Add documentation about the feature you added
- Make sure you have a clear description of what your PR is about
- Include screenshots
- Add Tests

## Releases

Releases are published to W&B's Artifactory npm registry as `@wandb/react-vis`.
Publishing is automated by `.github/workflows/publish.yml`, which runs when a
GitHub Release is published. Declaring a formal release still requires peer
review, and a reviewer should recommend the new version number (patch, minor or
major).

### Cutting a new version

 - Get your change merged to `main`.
 - Bump `version` in `packages/react-vis/package.json` on `main` (as recommended
   by the reviewer).
 - Publish a GitHub Release from `main` with a tag matching the new version
   (e.g. `v1.14.2`).
 - The workflow builds the package, sets its name to `@wandb/react-vis`, and
   publishes it to Artifactory. Published versions cannot be overwritten, so do
   not reuse a tag.
