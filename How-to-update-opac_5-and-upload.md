<sub>Update: Technology team, Oct 05th 2026<sub>

Back to [Home - SciELO Publishing Platform Guide](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)

- [How to update Opac_5](#how-to-update-opac_5)
- [How to update Upload](#how-to-update-upload)

***

## How to update Opac_5

- [Update from version v5.9.7 or older](#update-from-version-v5.9.7-or-older---create-a-backup-of-sqlitedb-file)
- [How to create a backup of MongoBD before update](#how-to-create-a-backup-of-mongodb)
- [Create OPAC_5 MongoDB credentials before update](https://github.com/scieloorg/opac_5/wiki/How-to-create-OPAC_5-MongoDB-users-and-set-authentication)
- [OPAC_5 Web App update](#opac_5-web-app-update)

***

### Update from version v5.9.7 or older - create a backup of SQLiteDB file

Before update the Opac_5, check if there is SQLiteDB file, `opac.sqlite`, in `data/` directory:

```console
ls -la data/
```
![image](https://github.com/user-attachments/assets/cbac9eeb-8a2d-4874-aabc-c329be057c26)

**If there is no SQLiteDB file, generate the backup of this by running the command:**

```console
docker compose cp -a opac_webapp:/tmp/opac.sqlite /tmp/opac.sqlite
```

### How to create a backup of MongoDB

#### Before update the Opac_5, generate the backup of the MongoBD and SQLiteDB by running the command:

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


#### After the update the Opac_5 and if is necessary you can run the restore command: 

```
make restore compose=docker-compose.yml RESTORE_DATE=2025-03-28
```

Look you can select the date to restore.


#### Scheduled daily backup

To ensure that your data is always available for any emergency and for restoration, it is possible to schedule it daily as a guarantee.

```
crontab -e
```

```
0 2 * * * cd /path/to/the/project && make backup compose=docker-compose.yml >> /var/log/opac_backup.log 2>&1
```

Run daily at 2 AM. 


### OPAC_5 Web App update

#### Access the application folder where Upload was installed by running this command:
```console
cd opac_5
```

#### Check if the following files are up-to-date. The version v5.10.2 is used in this examples:
* Makefile: https://raw.githubusercontent.com/scieloorg/opac_5/refs/tags/v5.10.2/Makefile
* docker-compose.yml: https://raw.githubusercontent.com/scieloorg/opac_5/refs/tags/v5.10.2/docker-compose.yml

#### Update the version in VERSION file:
Change it to the version to be update.

#### Get the latest Docker image by running this command:

```console
make update_webapp compose=docker-compose.yml
```

***

## How to update Upload

**ATTENTION**: Special instructions to update Upload which version is **previous to v2.7.4**.
https://github.com/scieloorg/opac_5/wiki/How-to-transferer-static-files-from-the-host-to-a-docker-volume

### Access the application folder where Upload was installed by running this command:
```console
cd upload
```

### Make a database backup by running the command:
```console
make dump_data compose=production.yml
```

### Check if the following files are up-to-date. The version v2.10.4 is used in this examples:
* Makefile: https://raw.githubusercontent.com/scieloorg/scms-upload/refs/tags/v2.10.4/Makefile
* production.yml: https://raw.githubusercontent.com/scieloorg/scms-upload/refs/tags/v2.10.4/production.yml
* VERSION: https://raw.githubusercontent.com/scieloorg/scms-upload/refs/tags/v2.10.4/VERSION

> Just after ensure the environment variable is set on this file execute the update command.

### Get the latest Docker image by running this command:
```console
make update_webapp compose=production.yml
```

### Database migration may be required.
Repeat the following commands until you are informed that all migrations have been applied.
During this process, other different commands may be requested. If so, also execute them in the django container.

```console
make django_makemigrations compose=production.yml
make django_migrate compose=production.yml
```
