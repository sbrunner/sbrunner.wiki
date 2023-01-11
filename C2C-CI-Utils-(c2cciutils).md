# c2cciutils

Collection of tools to be used in a CI, especially on GitHub

Tested in the following environment:
* Renovate to manage the dependency updates
* Poetry with some plugins to create the Python package
* Be able to publish Python package and Docker images
* GitHub
* Gopass (gs/ci, not required)

## All tools - long list

* c2cciutils
* c2cciutils-checks
* c2cciutils-pull-request-checks
* c2cciutils-audit
* c2cciutils-publish
* c2cciutils-clean
* c2cciutils-google-calendar
* c2cciutils-k8s-install
* c2cciutils-k8s-db
* c2cciutils-k8s-wait
* c2cciutils-k8s-logs
* c2cciutils-pin-pipenv
* c2cciutils-docker-logs
* c2cciutils-trigger-image-update
* c2cciutils-download-applications
* c2cciutils-docker-versions-gen

## Main one

* `c2cciutils-checks` Run the checks on the project, probably will be replaced by [pre-commit](https://pre-commit.com/)
* `c2cciutils-pull-request-checks` Used to check a pull request title and commit title, and add a link to Jira on issue found on the branch name
* `c2cciutils-audit` Do a dependency audit with Snyk
* `c2cciutils-publish` Publish the project
* `c2cciutils-clean` Clean the Docker images related to a branch on Docker hub
* `c2cciutils-docker-logs` Nice (in GitHub) Docker logs

## c2cciutils-checks
![image](https://user-images.githubusercontent.com/353872/211514292-cb1aa1a3-72eb-4a35-8f5b-221fb1f89967.png)

## c2cciutils-docker-logs
![image](https://user-images.githubusercontent.com/353872/211514564-28cf7473-767a-48b0-a671-e50fe0f53fa4.png)


## c2cciutils-publish

### Python packages
* With defaults configuration it will be published on a tag

We have the environment variables `VERSION`, `VERSION_TYPE`, `IS_MASTER` to be able to calculate the version [with](https://github.com/camptocamp/c2cciutils/blob/master/example-project/pyproject.toml#L59-L71) 
```
format-jinja = """
{%- if env.get("VERSION_TYPE") == "version_branch" -%}
{{serialize_pep440(bump_version(base, 1 if env.get("IS_MASTER") == "TRUE" else 2), dev=distance)}}
{%- elif distance == 0 -%}
{{serialize_pep440(base)}}
{%- else -%}
{{serialize_pep440(bump_version(base), dev=distance)}}
{%- endif -%}
"""
``` 
Use the [poetry-dynamic-versioning](https://pypi.org/project/poetry-dynamic-versioning/) Poetry plugin

### Docker images
C2cciutils expect that the image is built to the `latest` tag, and will retag with the desired one.

With defaults configuration, it will be published image on:
* Feature branches
* Base branch (master, 1.0, 1.1, ...)
* Tags (1.0.0, 1.0.1, ...)
* Rebuild of the base branch

## [Example project](https://github.com/camptocamp/c2cciutils/tree/master/example-project)

Make to works well with Poetry and Renovate.

With all the predefined workflows:
- [audit.yaml](https://github.com/camptocamp/c2cciutils/blob/master/example-project/.github/workflows/audit.yaml)
- [auto-review.yaml](https://github.com/camptocamp/c2cciutils/blob/master/example-project/.github/workflows/auto-review.yaml)
- [clean.yaml](https://github.com/camptocamp/c2cciutils/blob/master/example-project/.github/workflows/clean.yaml)
- [main.yaml](https://github.com/camptocamp/c2cciutils/blob/master/example-project/.github/workflows/main.yaml)
- [pr-checks.yaml](https://github.com/camptocamp/c2cciutils/blob/master/example-project/.github/workflows/pr-checks.yaml)

### Python packages
* With defaults configuration it will be published on a tag

C2cciutils will edit the `Chart.yaml` to put the desired version and publish it using [Chart Releaser](https://github.com/helm/chart-releaser).