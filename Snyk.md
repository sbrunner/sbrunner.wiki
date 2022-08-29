# Snyk presentation

## What's does Snyk check

* GitHub repository
  * Python dependency (`requirements.txt`, but not `pyproject.toml`, `poetry.lock`)
  * JavaScript dependencies (`package.json`, but not the `package-lock.json`)
  * Helm and k8s files
  * Code sources vulnerabilities (like Bandit)
* DockerHub repository
  * Installed Debian packages.
  * `requirements.txt` (but not the installed packages).
  * `package.json` (but not the installed packages).
* Kubernetes Cluster
  * Not tested
* CLI
  * Everything above

## Limitation

* The web interface does not support Poetry and `package-lock.json` files.
* When we add a project in the web interface, he lists the files to check, and will not update this list.

## The command line

Some more functionalities are available with the cli with plugins.
Like Poetry: https://snyk.io/blog/python-poetry-package-manager/.

He doesn't create a stored list of files :-).

## What's I plane to do on the GeoMapFish linked projects (including docker images like MapServer)

* Wait to have a Business plan.
* Replace the Homemade audit script to detect the vulnerabilities on the dependency by `snyk monitor --all-projects --target-reference=<branch>` to run a check on the repository and send it to Snyk to have a dashboard.
* Run `snyk code` to test the code of the project.
* Automatically create pull request using `snyk fix`.
* See what we can do with the report.

## In Live
https://app.snyk.io/org/camptocamp
