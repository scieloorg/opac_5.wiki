Update: Development team, 12-Jul-2024

Back to [Home - SciELO Publishing Platform Guide](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)


## How to update Opac_5
Access the application folder where Upload was installed by running this command:
```console
cd opac_5
```

Get the updated files from repository by running this command:
```console
git pull
```

Get the latest Docker image by running this command:

```console
make update compose=docker-compose.yml
```
or

```console
make update COMPOSE_DEV=docker-compose.yml
```


## How to update Upload

Access the application folder where Upload was installed by running this command:
```console
cd upload
```

Get the updated files from repository by running this command:
```console
git pull
```

Get the latest Docker image by running this command:
```console
make update compose=production.yml
```

Database migration may be required.
Repeat the following commands until you are informed that all migrations have been applied.
During this process, other different commands may be requested. If so, also execute them in the django container.

```console
make django_makemigrations compose=production.yml
make django_migrate compose=production.yml
```
