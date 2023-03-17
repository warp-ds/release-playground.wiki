## 1. Install dependencies

Install semantic-release and its plugins as dev dependencies

```
pnpm i -D semantic-release @semantic-release/changelog @semantic-release/git
```

## 2. Configure semantic-release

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

## 3. Update published files

Some files are always included in the release. They should be updated respectively.

### LICENSE

Add [Apache-2.0` LICENSE file](https://github.com/warp-ds/release-playground/blob/next/LICENSE) to the root directory.

### package.json

Update package.json with the following:
- add a `"repository"` property with the [git origin url](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
- make sure `"main"` property doesn't point to a file we don’t want to publish to NPM
- add `"files"` property specifying a list of folders/files we want to publish to NPM, e.g. `["dist"]`
- add `"publishConfig": { “access”: “public” }` to tell NPM that the package is publicly accessible 
- add `"license": "Apache-2.0"`

### README.md

Update README.md with instructions on automated releases.

## 4. Build assets 

Build assets to a directory specified in `package.json`'s `"files"` property.

## 5. Add Github Actions workflows

- add a [pr-title-linter.yml file](https://github.com/warp-ds/release-playground/blob/next/.github/workflows/pr-title-linter.yml) to ensure titles of PRs that can be squashed to `alpha` are following [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/#summary)
- add a [release.yml file](https://github.com/warp-ds/release-playground/blob/next/.github/workflows/release.yml) to `.github/workflows/` directory in order to trigger a release job with semantic-release 
- add an [update-dev-branch.yml file](https://github.com/warp-ds/release-playground/blob/next/.github/workflows/update-next.yml) to make sure the `alpha`/`next` branch is always up to date with the lastest `main`/`master`. This is necessary to avoid git history divergence when a release to NPM results in a semantic-release-bot commit being pushed to `main`/`master` after a merge from `alpha`/`next`

## 6. Add support for commitizen

As the version published will depend on the commit message structure, add [commitizen](https://github.com/commitizen/cz-cli) to the project to help developers follow this structure. 

- install commitizen

```
npm install -g commitizen
```

- install cz-conventional-changelog as dev dependency

```
pnpm i -D cz-conventional-changelog
```

- add config and `commit` script to `package.json`
```
"scripts": {
  "commit": "cz",
},
...
"config": {
    "commitizen": {
      "path": "./node_modules/cz-conventional-changelog"
    }
  }
```

## 7. Github

- set up `alpha` branch as default until 1.0.0 version is released. This way all development will result in releases of alpha versions first (`1.0.0-@alpha.x`)
- make sure `NPM_TOKEN` is added to the repo (preferably on an organisation level). If not available, ask [Warp core team](https://github.com/orgs/warp-ds/teams/warp-core-team) for help.
- `GITHUB_TOKEN` is generated automatically during the github action workflow

## 8. Add support for automated Eik releases ([official Eik docs](https://eik.dev/))

- make sure `EIK_TOKEN` is added to the repo or organisation your repo is living in. If not available, ask [Warp core team](https://github.com/orgs/warp-ds/teams/warp-core-team) for help.
- install `@eik/cli` as dev dependency
- add `"eik:login": "eik login"` to the `scripts` in `package.json` - The login command will ask for a server URL and a server key. Once the server key from the previous step is entered, the client will authenticate with the server ([more info here](https://eik.dev/docs/client_login#the-eik-login-command)). 
- add `"eik:publish": "eik publish"`to the `scripts` in `package.json` - upload assets to a server ([more info in the docs](https://eik.dev/docs/client_login#once-logged-in))

Example on how it can look like after 2 previous steps 👇: 
```
  "scripts": {
    "eik:login": "eik login",
    "eik:publish": "eik publish"
  },
```
- define following Eik configuration in the `package.json`. Values placed in this configuration tell the Eik client where the Eik server is located, which files to package, name, version and so on. Eik will use the `name` and `version` fields from `package.json` if they are omitted the configuration.

```
"eik": {
  "server": "https://assets.finn.no",
  "type": "package",
  "files": "./dist/eik"
},
```

It is also possible to add the configuration to the `eik.json`. Be aware that in that case you'll need to provide both `name` and `version` manually in the file. More info [here](https://eik.dev/docs/overview_eik_json) in the official docs

- make sure you have an Eik login and publish step in the `release.yml` (Make also sure you have the `build` step updated if you need to build assets for Eik, if applicable)
```
- name: Eik login and publish
  run: pnpm run eik:login -k $EIK_TOKEN && pnpm run eik:publish || true
  env:
    EIK_TOKEN: ${{ secrets.EIK_TOKEN }}
```


 

