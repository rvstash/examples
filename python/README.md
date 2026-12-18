# Python / PyPI

This is a minimal Python package built with Hatchling. Select a Ravenstash repository with PyPI enabled, build the distributions, and publish through the `rvs` uv wrapper:

```bash
rvs art select acme/packages
rvs uv build
rvs uv publish
```

`rvs uv publish` discovers the upload endpoint, supplies a temporary credential, and asks you to confirm the destination and files. `rvs uv` commands write no token or Ravenstash index URL into `pyproject.toml`. `rvs art native init` writes the default index there, without a credential, when you ask it to: run it once in your own copy of the project to pin it to your repository or mirror, so that everyone who installs it, and your CI, uses the same one.

```bash
rvs art native init
```

It shows the change and writes nothing until you confirm. Review it and commit the files it lists. This example commits no pin: a pin to the example's own repository would point at one you cannot read. In a pinned project, `rvs uv` installs through the pin instead of your selection, and publishes to it when the pin is a repository. `rvs pip`, `rvs python -m build`, and `rvs twine` keep using your selection.

Verify the exact version from a clean environment:

```bash
rvs pip install ravenstash-example==1.0.0
python -c 'from ravenstash_example import registry_greeting; print(registry_greeting())'
```

To build with pypa/build instead of uv, `rvs python -m build` installs the build requirements from the selected repository:

```bash
rvs python -m build
```

You can also publish the built files with Twine:

```bash
rvs twine upload dist/*
```

See [Publish Python packages](https://docs.ravenstash.com/pypi/publish/) and [Install Python packages](https://docs.ravenstash.com/pypi/install/).
