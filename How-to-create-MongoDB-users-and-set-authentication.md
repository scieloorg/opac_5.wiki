<sub>Created: Technology Team - Set 18th 2026</sub>

## Create MongoDB Users

1. Access OPAC_5 work dir and MongoDB shell, using the command:

`docker compose exec opac_mongo mongosh admin`

2. In `admin` database, create a root user:

```
db.createUser( { user: "mongoadmin",
                 pwd: passwordPrompt(),  // Or  "<cleartext password>"
                 roles: [ { role: "root", db: "admin" },
                          { role: "readAnyDatabase", db: "admin" },
                          "readWrite"] } )
```

3. It must return `{ ok: 1}`, but it is possible to check running command `show users`:

```
show users
[
  {
    _id: 'mongoadmin.root',
    userId: UUID(''),
    user: 'root',
    db: 'admin',
    roles: [ { role: "root", db: "admin" },
             { role: "readAnyDatabase", db: "admin" },
             "readWrite"],
    mechanisms: [ 'SCRAM-SHA-1', 'SCRAM-SHA-256' ]
  }
]
```

4. In `opac` database, create an user to OPAC_5 app:

```
db.createUser( { user: "opac",
                 pwd: passwordPrompt(),  // Or  "<cleartext password>"
                 roles: [ { role: "dbAdmin", db: "opac" },
                          { role: 'readWrite', db: 'opac' } ] } )
```

5. It must return `{ ok: 1}`, but it is possible to check running command `show users`:

```
show users
[
  {
    _id: 'opac.opac',
    userId: UUID(''),
    user: 'opac',
    db: 'opac',
    roles: [ { role: "dbAdmin", db: "opac" },
             { role: 'readWrite', db: 'opac' } ],
    mechanisms: [ 'SCRAM-SHA-1', 'SCRAM-SHA-256' ]
  }
]
```

## Set MongoDB Users to authentication

1. Add `MONGO_INITDB_ROOT_USERNAME` and `MONGO_INITDB_ROOT_PASSWORD` environment vars to MongoDB service in `docker-compose.yml` file:

```docker-compose.yml

opac_mongo:
    image: mongo:8.0
    container_name: opac_mongo
    restart: unless-stopped
    user: mongodb
    hostname: opac-mongo
    volumes:
        - ../data_opac/db:/data/db:rw
        - ../data_opac/backups:/data_opac_dev/backups:rw
### Add this block
    environment:
        - MONGO_INITDB_ROOT_USERNAME=<created root user>
        - MONGO_INITDB_ROOT_PASSWORD=<root user password>
###
```

2. Change `.envs/.production/.mongo` file to set `OPAC_MONGODB_USER`, `OPAC_MONGODB_PASS` and `OPAC_MONGODB_AUTH_SOURCE` vars:

```.envs/.production/.mongo
OPAC_MONGODB_USER=<created OPAC_5 app user>
OPAC_MONGODB_PASS=<OPAC_5 app user password>
OPAC_MONGODB_AUTH_SOURCE=opac
```

3. Upgrade MongoDB and Webapp services running the command: `make up compose=docker-compose.yml`

4. Check if all the services are running: `make ps compose=docker-compose.yml`. Also, access the new website to confirm it is working correctly.

5. If it is OK, change `docker-compose.yml` file again to add the command to activate MongoDB authentication:

```docker-compose.yml

opac_mongo:
    image: mongo:8.0
    container_name: opac_mongo
    restart: unless-stopped
    user: mongodb
    hostname: opac-mongo
### Add this line
    command: ["mongod", "--auth"]
###
    volumes:
        - ../data_opac/db:/data/db:rw
        - ../data_opac/backups:/data_opac_dev/backups:rw
    environment:
        - MONGO_INITDB_ROOT_USERNAME=***
        - MONGO_INITDB_ROOT_PASSWORD=***
```

6. Upgrade MongoDB service running the command: `make up compose=docker-compose.yml`
