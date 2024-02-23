GHCI
====

Avantages:
- Ne plus à avoir à maintenir une quiriel de workflow.
- Ne plus avoir de secret dans les CI.
- Probablement plus résistant aux bans abusifs.

L'utilisateur de bot ne servirait plus qu'à:
- Permettre à Kubernetes de télécharger les images privées.
- Permettre l'initialisation de gopass CI (bien que cela avec une application, mais cela nécessiterait de mettre les secrets de l'application utilisée dans les workflow)

L'upload des images Docker sur ghci doit être possible avec le token par defaut de gitzub avec
```yaml
permissions:
  package: write
```
La création les release helm doit être tester avec:
```yaml
permissions:
  content: write
  release: write
```

Dans Gopass CI, il n'y aurait plus de secrets relatifs à GitHub.

Inconvénients:
- Il faut le faire :-)

Projet en cours.

Will be bases on 3 services:
- A web server, to serve a few pages and fill a queue, does almost nothing.
- A queue processor, do allmost everything.
- A command that can be trigger by a cron, used to add special event in the job to do periodic task.

Architecture based on modules.

One instance can mange multiple GitHub applications.

Pyramid OGC API
===============

Avance lentement

Reste à faire
- Features API avec exemple [#8](https://github.com/camptocamp/pyramid-ogcapi/issues/8), [#11](https://github.com/camptocamp/pyramid-ogcapi/issues/11)
- Integrate OpenLayers [#4](https://github.com/camptocamp/pyramid-ogcapi/issues/4) e.g. [here](http://localhost:9123/ogcapi/collections): 
- Paging [#3](https://github.com/camptocamp/pyramid-ogcapi/issues/3), requires [#8](https://github.com/camptocamp/pyramid-ogcapi/issues/8)
- Fix the links...

Question toujours ouverte:
- Comment générer le fichier de spécification OpenAPI.
- Comment fonctionne, comment géré les [conformances](http://localhost:9123/ogcapi/conformance).

[Swager UI](http://localhost:9123/ogcapi/docs/)