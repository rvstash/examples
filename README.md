# Ravenstash examples

Copyable projects and CI configurations for Ravenstash. The examples use [`rvs`](https://docs.ravenstash.com/cli/overview/) to run standard package and OCI clients with temporary credentials; they do not store registry tokens in project files.

| Workflow | Example |
| --- | --- |
| Python / PyPI | [`python/`](python/) |
| npm | [`npm/`](npm/) |
| Maven | [`maven/`](maven/) |
| Container images | [`container/`](container/) |
| Helm OCI charts | [`helm/`](helm/) |
| GitHub Actions | [`ci/github-actions/`](ci/github-actions/) |
| GitLab CI/CD | [`ci/gitlab/`](ci/gitlab/) |

## Before you start

Install `rvs` and the native tool used by the example:

```bash
curl -fsSL https://ravenstash.com/install.sh | bash
rvs --version
```

For interactive work, sign in, choose the account that owns the repository, and select the exact `namespace/repository` target:

```bash
rvs auth login
rvs account switch AcmeHQ
rvs art repo list
rvs art select acme/packages
rvs status
```

The selected repository must have the format required by the example: PyPI, npm, Maven, or OCI. Container images and Helm charts share one OCI format.

## Try the examples

Run commands from the corresponding example directory:

```bash
# Python
rvs uv build
rvs uv publish
rvs pip install ravenstash-example==1.0.0

# npm (or the same commands with rvs pnpm)
rvs npm test
rvs npm pack --dry-run
rvs npm publish

# Maven
rvs mvn deploy
rvs mvn dependency:get -Dartifact=com.acme:ravenstash-example:1.0.0

# Container
rvs docker build -t acme/example:1.0.0 .
rvs docker push acme/example:1.0.0

# Helm OCI
rvs helm lint .
rvs helm package .
rvs helm push ravenstash-example-1.0.0.tgz charts
```

Publishing commands display the account, target, and content before asking for confirmation. Use `--rvs-yes` only in a guarded automation job.

## CI authentication

The CI examples use CI federation: jobs sign in with the CI provider's short-lived OIDC token, so no Ravenstash secret is stored in CI. In the Ravenstash web app, create a *workload* in the account or organization that owns the target repository, add a trust rule for your repository, and put its reference (`wk_...`) in the CI file. `rvs` exchanges the job's OIDC token for a short-lived session whenever a command needs one, and Ravenstash accepts it only when a trust rule matches the job. CI federation needs `rvs` 0.22.0 or later and, in GitHub Actions, `rvstash/setup-ravenstash` 0.3.0 or later with `auth: oidc`.

The examples keep reading and publishing apart. Code that a job runs, such as build backends, install scripts, and tests, can act with everything the job is allowed to do, and in GitHub Actions any step of a job with `id-token: write` can request an OIDC token:

- **Build and test jobs** run your code. The Python build needs `id-token: write` and a workload whose trust allows **read** access, to install build dependencies from Ravenstash; the npm example has no dependencies and gets no Ravenstash access at all.
- **Publish jobs** download the built files and upload them with `--rvs-yes`, without running project code. They run in a `ravenstash-publish` environment with required reviewers (GitHub) or a protected environment (GitLab), and name a workload whose trust allows publishing only from that environment.

In GitLab CI, jobs extend the `.rvs` template of the [`setup-ravenstash` component](https://gitlab.com/ravenstash/setup-ravenstash), which hands the job its token as `RVS_OIDC_TOKEN` and runs `rvs auth ci check` before the script: it shows the account and workload the job signs in as, or why it was refused.

Release workflows pin every action to a commit SHA and turn caches off, so nothing restored from another run reaches the job that publishes. Replace `FULL_COMMIT_SHA` with the commit of the `setup-ravenstash` release you use.

Without CI federation, store a personal access token or organization automation token as a masked CI secret and expose it as `RVS_TOKEN` instead of `RVS_WORKLOAD`: a **Reader** token for build jobs and a **Publisher** token, scoped to the target repository and kept in the protected environment, for publish jobs.

Replace `acme/packages` and the workload references (`wk_...`) in the CI files with the exact target and workloads shown in Ravenstash. See the [GitHub Actions](https://docs.ravenstash.com/ci/github-actions/) and [GitLab CI/CD](https://docs.ravenstash.com/ci/gitlab-ci/) guides.

CI jobs install an exact `rvs` version so a new CLI release cannot change a pipeline unannounced. The CLI is pre-1.0 and can change commands between minor releases; raise the version deliberately after reading the [changelog](https://github.com/rvstash/ravenstash-cli/blob/main/CHANGELOG.md). GitHub Actions use [`rvstash/setup-ravenstash`](https://github.com/rvstash/setup-ravenstash), pinned to a full commit SHA. GitLab jobs use the [`ravenstash/setup-ravenstash`](https://gitlab.com/ravenstash/setup-ravenstash) CI/CD component, pinned to a release, with its `version` input.

## Generated endpoints

You normally do not need to copy a URL: `rvs` discovers the endpoint for the selected target. The Ravenstash repository view shows generated endpoints when you need to configure a client that does not have an `rvs` wrapper.

Generated package endpoints use immutable namespace and repository references, for example:

```text
https://pypi.rvsta.sh/in/ar_23456789/simple/
https://npm.rvsta.sh/in/ar_23456789/
https://maven.rvsta.sh/in/ar_23456789/
```

OCI references use readable names and are refreshed by `rvs` after a rename:

```text
oci.rvsta.sh/acme/runtime-images/acme/example:1.0.0
```

Download and upload hosts remain separate for PyPI, npm, and Maven. OCI uses `oci.rvsta.sh` for both pulls and pushes.

## Documentation

- [Ravenstash quickstart](https://docs.ravenstash.com/getting-started/overview/)
- [Run native package tools through rvs](https://docs.ravenstash.com/cli/native-package-tools/)
- [PyPI quickstart](https://docs.ravenstash.com/pypi/quickstart/)
- [npm quickstart](https://docs.ravenstash.com/npm/quickstart/)
- [Maven quickstart](https://docs.ravenstash.com/maven/quickstart/)
- [Container quickstart](https://docs.ravenstash.com/container/quickstart/)
- [Helm OCI quickstart](https://docs.ravenstash.com/helm/quickstart/)

## License

The examples are available under the [MIT License](LICENSE).
