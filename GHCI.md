## Presentation status (2024-04-16)

### Project goals
* Use fewer secrets in the CI
* Don't have a bot account (not recommended by GitHub)
* Have fewer workflows to manage (I manage dozens of GitHub projects)

[next](#Advantages)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Advantages

Against action
- The application can easily handle multiple events
- No workflow needed to be maintained (at least the used Ubuntu version)

Against bot account
- No secret in the CI that can be stolen (not easy but possible)
- Not the right way for GitHub
- Many rights to the bot account that we can't easily know what's for (in the application it can be the same, but I added a structure to manage that).

[next](#Status)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Status

- Auto review -> not possible to make the application as a reviewer -> Should be done by a workflow!
- Activate [auto-merge](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Auto-review-merge-close) of a pull request (Done)
- Apply [patch](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Patch) from an artifact, useful to be used with auto fixer (Done)
- Create [changelog](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Changelog) in the release content, with update (Done)
- [Audit](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Audit) (Soon)
- Pull request check and all links (next one)
- Dashboard for project back reference, will use the information from Renovate, I need the information by minor version (GitHub didn't offer that) (planning)
- Clean old workflow (planning)
- Delete pull request/branch Docker image on close/deletion (planning)
- Dashboard for all project CI status (main and stabilization branches) (planning)
- Backport (planning)
- Pre-commit (idea)

[next](#Project-infrastructure)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Project infrastructure 

- One visible pod with the application (nearly just fill a queue, and provide application observability)
- One worker (do all the job)
- On job use to trigger (daily) cron job
- One database
- Currently no Redis

[next](#Module-definition)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Module definition

https://github.com/camptocamp/github-app-geo-project/blob/master/github_app_geo_project/module/__init__.py#L285

[next](#Project-installation)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Project installation

Currently, there tow GitHub application:
- https://github.com/apps/geo-ghci-int
- https://github.com/apps/geo-ghci-test (just to test new modules)
Those two applications use the same infrastructure.

I plan to create a new GitHub application (geo-ghci) on a new production infrastructure.

[next](#Endpoints)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Endpoints

- [Main page](https://geoservices-int.camptocamp.com/github)
- [Project page](https://geoservices-int.camptocamp.com/github/project/sbrunner/jsonschema2md) with logs
- [Application JSON schema](https://geoservices-int.camptocamp.com/github/schema.json) 
- [Transversal dashboard](https://geoservices-int.camptocamp.com/github/dashboard/audit)
- [Web hook](https://geoservices-int.camptocamp.com/github/webhook/geo-ghci-test)
- [Welcome](https://geoservices-int.camptocamp.com/github/welcome)
- [Output](https://geoservices-int.camptocamp.com/github/output/1) (not already used, will be removed if not needed, or transformed into a redirect to the logs page)?

[next](#How-to-use-it)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## How to use it

If This just looks OK to you, subscribe to the production application (Ask for it)

Write your configuration file

If you have many projects that should have the same configuration, write a new profile (in ArgoCD repository)

The other extensions possibilities are:

- Write your own module
- Create a specific/project GitHub application
- Separate the project in some (or less) parts: 
  - one core (-> pypi)
  - one for each module (-> pypi)
  - one for the application, no Python will create the Docker image (-> Docker registry)
- Create other application instance
- Create other Docker image
- Other?

[next](#Linked-point)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Linked point

- Use OpenID connect from pypi
- Publish the Docker images on GHCR using the standard GitHub token

[next](#Discussion)

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>

## Discussion

* Do you want to use it?
* Is there something you need/want to make usable?
* Other?

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>
