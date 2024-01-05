Mongo db use 2 volumes to store configuration and databases, we need to create new volume for our database then edit the mongodb volumes inside docker-compose.yml such example below:

```
mongodb:
    image: mongo:latest
    ports:
      - "27017:27017"
    volumes:
      - /var/lib/docker/volumes/emx-mongo-config/_data:/data/configdb:rw,z
      - /var/lib/docker/volumes/emx-mongo-data/_data:/data/db:rw,z
```

The volume need to be fixed to make sure the data is sustained.