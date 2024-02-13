Update project:
```
git pull
invoke submodule.update
docker compose build
docker compose run
```

Get separated JavaScript files: http://localhost:8069/?debug=assets

Change JS -> reload in the browser
Change Python -> restart composition
Change db -> `docker-compose run --rm odoo odoo --update <module>`
Change XML -> 

Pull request, update:
- `pending-merges.d/geospatial.yml`: add module
- `HISTORY.rst`: add line for the issue

https://github.com/camptocamp/geospatial/tree/website_geoengine/website_geoengine
https://github.com/camptocamp/geospatial/tree/website_geoengine/website_geoengine_store_locator/static/src