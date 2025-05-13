Update: Development team, 13-May-2025

Back to [Home - SciELO Publishing Platform Guide](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)

## How to update Opac_5

## Update from version v5.9.7 or older - create a backup of SQLiteDB file

Before update the Opac_5, check if there is SQLiteDB file, `opac.sqlite`, in `data/` directory:

```console
ls -la data/
```
![image](https://github.com/user-attachments/assets/cbac9eeb-8a2d-4874-aabc-c329be057c26)

**If there is no SQLiteDB file, generate the backup of this by running the command:**

```console
docker compose cp -a opac_webapp:/tmp/opac.sqlite /tmp/opac.sqlite
```

## How to create a backup of MongoBD

**Before update the Opac_5, generate the backup of the MongoBD and SQLiteDB by running the command:**

```console
make backup compose=docker-compose.yml
```

For version v5.9.8 or older, generate MongoDB backup running the command:

```console
make mongodb_backup compose=docker-compose.yml
```

This command will create a folder on the structure ../data_opac_prod/backups/`"%Y-%m-%d"`. 

The structure example:

![Screenshot 2025-04-07 at 09 08 48](https://github.com/user-attachments/assets/14627efc-89ad-4d53-917e-f4c13262d3a5)

**IMPORTANT**: Check if exists size on the files. 


## After the update the Opac_5 and if is necessary you can run the restore command: 

```
make restore compose=docker-compose.yml RESTORE_DATE=2025-03-28
```

Look you can select the date to restore.


## Scheduled daily backup

To ensure that your data is always available for any emergency and for restoration, it is possible to schedule it daily as a guarantee.

```
crontab -e
```

```
0 2 * * * cd /path/to/the/project && make backup compose=docker-compose.yml >> /var/log/opac_backup.log 2>&1
```

Run daily at 2 AM. 


### Opac_5 update

Get the OPAC_5 version to update from repository by running this command (the v5.9.8 is used in this example):
```console
wget https://github.com/scieloorg/opac_5/archive/refs/tags/v5.9.8.tar.gz
```

Unpack OPAC version file:
```console
tar -xvf v5.9.8.tar.gz
```

Update OPAC_5 files, copying the files:
```console
cp -r opac_5-5.9.8/* opac_5/.
```

Access the application folder where Upload was installed by running this command:
```console
cd opac_5
```

Execute the following command to create `opac_5/.envs/.production`

```console
mv opac_5/.envs/.production-template opac_5/.envs/.production 
```

In this folder exists the following files: 

![Screenshot 2024-09-18 at 16 48 57](https://github.com/user-attachments/assets/6b9195b6-436c-4d2f-a663-7dd9de7bbf99)

All this files are environment variable.

Get the latest Docker image by running this command:

```console
make update compose=docker-compose.yml
```
or

```console
make update COMPOSE_DEV=docker-compose.yml
```


## How to update Upload

**ATTENTION**: Special instructions to update Upload which version is **previous to v2.7.4**.
https://github.com/scieloorg/opac_5/wiki/How-to-transferer-static-files-from-the-host-to-a-docker-volume

Get the Upload version to update from repository by running this command (the v2.7.7 is used in this example):
```console
wget https://github.com/scieloorg/scms-upload/archive/refs/tags/v2.7.7.tar.gz
```

Unpack Upload version file:
```console
tar -xvf v2.7.7.tar.gz
```

Update Upload files, copying the files:
```console
cp -r scms-upload-2.7.7/* upload/.
```

Access the application folder where Upload was installed by running this command:
```console
cd upload
```

Make a database backup by running the command:
```console
make dump_data compose=production.yml
```

> Just after ensure the environment variable is set on this file execute the update command.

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
