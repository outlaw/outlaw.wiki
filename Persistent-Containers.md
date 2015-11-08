Outlaw uses Docker compose underneath for the container lifecycle. 

Docker compose by default (1.5.0) will recreate the containers in the `docker-compose.yml`, this includes any data volume only containers.

The work around is to remove the container entry from the `docker-compose.yml` and create the data only volume outside of docker-compose. For example:

```
docker run --name dbdata docker-registry.in.jqdev.net/hooroo-postgresql:stable echo "Postgres data container"
```

This will create a docker data only container called `dbdata`. This can be referenced in `docker-compose.yml` and joined together.

```
db:
  image: d92df8700edd
  environment:
    - DATABASE_USERNAME=deploy
  ports:
    - "5432"
  volumes_from:
    - dbdata
```

Now your data is persistent outside of docker-compose + outlaw.


Issues:  
https://github.com/docker/compose/issues/613
https://github.com/docker/compose/issues/942
https://github.com/docker/compose/issues/1896
https://github.com/docker/compose/issues/1210
