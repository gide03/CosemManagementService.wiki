Mongo db uses 2 volumes to store configuration and databases. From this, we need to create new volume for our database. After that, you need to edit the mongodb volumes inside docker-compose.yml such example below:

```
mongodb:
    image: mongo:latest
    ports:
      - "27017:27017"
    volumes:
      - /var/lib/docker/volumes/emx-mongo-config/_data:/data/configdb:rw,z
      - /var/lib/docker/volumes/emx-mongo-data/_data:/data/db:rw,z
```