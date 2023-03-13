## Install dependencies

Install semantic-release and its plugins as dev dependencies

```
pnpm i -D semantic-release @semantic-release/changelog @semantic-release/git
```

## Configure semantic-release

Add a `.releaserc.json` configuration file to the root directory

- set `main` (or `master`) as the default branch for NPM releases.
- add `alpha` branch as prerelease branch. After the first major release to NPM, we might want to rename prerelease branch to "next" or remove it completely. It depends what contribution process the warp core team has the agreed to.
- add [@semantic-release/commit-analyzer](https://www.npmjs.com/package/@semantic-release/commit-analyzer) plugin to analyze commits with [conventional-changelog](https://github.com/conventional-changelog/conventional-changelog)
- add [@semantic-release/release-notes-generator](https://www.npmjs.com/package/@semantic-release/release-notes-generator) plugin to generate changelog content with [conventional-changelog](https://github.com/conventional-changelog/conventional-changelog)
- add [@semantic-release/changelog](https://www.npmjs.com/package/@semantic-release/changelog) plugin to create or update a changelog file
- add [@semantic-release/npm](https://www.npmjs.com/package/@semantic-release/npm) plugin to publish a [npm](https://www.npmjs.com/) package and set "release" as directory path in which to write the package tarball.
- add [@semantic-release/github](https://www.npmjs.com/package/@semantic-release/github) plugin to publish a [GitHub release](https://help.github.com/articles/about-releases) and comment on released Pull Requests/Issues. Include `.tgz` files from the `release` directory to be uploaded to the release
- add [@semantic-release/git](https://www.npmjs.com/package/@semantic-release/git) plugin to commit release assets to the project's [git](https://git-scm.com/) repository.

The end result should look like this:

```
{
  "branches": [{ "name": "main" }, { "name": "alpha", "prerelease": true }], 
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    "@semantic-release/changelog",
    ["@semantic-release/npm", { "tarballDir": "release" }],
    ["@semantic-release/github", { "assets": "release/*.tgz" }],
    "@semantic-release/git"
  ]
}
```

Read more on semantic-release configuration [here](https://semantic-release.gitbook.io/semantic-release/usage/configuration)

## Update `package.json`

- add a `"repository"` property with the [git origin url](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
- make sure `"main"` property doesn't point to a file we don’t want to publish to NPM
- add `"files"` property specifying a list of folders/files we want to publish to NPM, e.g. `["dist"]`
- add `"publishConfig": { “access”: “public” }` to tell NPM that the package is publicly accessible 
- add `"license": "Apache-2.0"`

## Build assets 

Build assets to a directory specified in `package.json`'s `"files"` property.

## Add a release step to github actions workflow

Create a `release.yml` file in `.github/workflows/` directory on the root of the project with the following setup:

```
name: Release
on:
  push:
    branches:
      - main
      - next
jobs:
  release:
    name: Release
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: current
      - uses: pnpm/action-setup@v2
        with:
          version: 7
          run_install: true
      - name: Install dependencies
        run: pnpm install
      - name: Build
        run: pnpm build
      - name: Release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
        run: npx semantic-release
```

## Update files

Some files are always included in the release, like `README.md` and `LICENSE`.
Make sure to update them respectively.

## Github

- set up `alpha` branch as default until 1.0.0 version is released. This way all development will result in releases of alpha versions first (`1.0.0-@alpha.x`)
- make sure `NPM_TOKEN` is added to the repo (preferably on an organisation level). If not available, ask [Warp core team](https://github.com/orgs/warp-ds/teams/warp-core-team) for help.
- `GITHUB_TOKEN` is generated automatically during the github action workflow
