# npm

This is a minimal scoped npm package. Select a Ravenstash repository with npm enabled, test and inspect the package, then publish through the `rvs` wrapper:

```bash
rvs art select acme/packages
rvs npm test
rvs npm pack --dry-run
rvs npm publish
```

The selected target determines the upload registry. `rvs` supplies a temporary credential and asks you to confirm the destination and package; `rvs npm` and `rvs pnpm` commands store no Ravenstash URL or token in `package.json` or `.npmrc`. `rvs art native init` writes the registry to the project `.npmrc`, without a token, when you ask it to: run it once in your own copy of the project to pin it to your repository or mirror, so that everyone who installs it, and your CI, uses the same one.

```bash
rvs art native init
```

It shows the change and writes nothing until you confirm. Review it and commit the files it lists. This example commits no pin: a pin to the example's own repository would point at one you cannot read. In a pinned project, `rvs npm` and `rvs pnpm` install through the pin instead of your selection, and publish to it when the pin is a repository.

pnpm works the same way through `rvs pnpm`:

```bash
rvs pnpm test
rvs pnpm publish --no-git-checks
```

Verify the exact version in a clean project:

```bash
rvs npm install @acme/ravenstash-example@1.0.0
rvs pnpm add @acme/ravenstash-example@1.0.0
```

pnpm 11 and later skip versions published less than a day ago when they resolve a range, so install a version you just published by its exact version.

See [Publish npm packages](https://docs.ravenstash.com/npm/publish/) and [Install npm packages](https://docs.ravenstash.com/npm/install/).
