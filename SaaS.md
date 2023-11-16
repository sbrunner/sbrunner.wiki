Better introduction

https://github.com/organizations/camptocamp/settings/apps/geo-saas-int/permissions

https://github.com/camptocamp/demo_geomapfish/tree/saas


The client project contains only the project files (QGIS project, configuration, theme icons, eventually some CSS)
He didn't contain GitHub Workflow, Docker file, any file related to a specific version of GeoMapFish.

The project should only be in the GitHub application.

```mermaid
graph LR;
    GitHub[Client project on GitHub] -->|push| GitHubApp[GitHub App]
```

When the client push a commit in the repository, the GitHub App is triggered and build the Docker image (just with the project files, eventually cleaned and the `cp` command).

```mermaid
graph LR;
    GitHubApp[GitHub App] -->|build-push| Registry[Docker registry]
```

The image is pushed to a private Docker registry, and the image sha will be used by Kubernetes.

In the Kubernetes Pod an init container is added to add all the required configuration specific to one version of GeoMapFish or related to the infrastructure.

```mermaid
graph LR;
    PDI[Project Docker Image] --> CIC[Init container that convert the configuration]
    CIC --> GMF[GeoMapFish application]
```

Questions:
  - int/prod application -> cost?
  - application blue/green switch -> cost?
  - one or too Pods that serve the application -> cost?
    => 1 - 8 Pods to serve a project (depending on the quality we want to offer)
  - only QGIS easy to create project?
  - mutualize the resources (one GeoMapFish and one QGIS that serve more than one project)
    => needs some development, can be source of security issues
    

In therm of dev except for the resources mutualization it can be relay quick to have a solution. 
We just need:
- Create a GitHub application that creates a Docker image.
- Create the init container that completes the configuration.


