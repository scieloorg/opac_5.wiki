_Translation: Lilian Calò, 04-Mar-2024_
Update: Development team, 04-Mar-2026

Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)


## Installation
1. It is recommended that you create a new user group and a specific user for the applications. Do not use the root user to avoid permission problems.
2. Create a (new) folder called upload.
```console
mkdir upload 
```

3. Access the link https://github.com/scieloorg/scms-upload/releases to check the latest release. E.g.: v2.3.6
 
4. Open a terminal in the newly created folder and download the application upload from GitHub. 

```console
wget -O upload-v2.3.6.tar.gz https://github.com/scieloorg/scms-upload/archive/refs/tags/v2.3.6.tar.gz
```

5. Extract files from upload_latest.zip file
```console
tar -xvf upload-v2.3.6.tar.gz
```

6. After extracting from tar.gz file, a folder called scms-upload-v2.3.6 will be created

7. Rename scms-upload-v2.3.6 to upload

```console
mv scms-upload-2.3.6 upload

```

8. Enter the upload folder that was created after the clone:

```console
cd upload
```

9. Make sure that the folder has the appropriate group and user and guarantee read, write, and execute permissions for the group and user.

```console
sudo groupadd group
```

```console
sudo chown -R user:group .
sudo chmod 775 -R .
```

## Configuration
### E-mail service configuration
Create the file .envs/.production/.django, using as a model https://github.com/scieloorg/scms-upload/blob/main/.envs/.production-template/.django, and completing the variables in the `EMAIL section`

### Database configuration
Create the file .envs/.production/.postgres, using as a model https://github.com/scieloorg/scms-upload/blob/main/.envs/.production-template/.postgres

## Build

Inside the upload folder, execute the following command to start the application using Docker and docker-compose, this command will upload the Upload application services: 

```console
docker login
make build compose=production.yml
```

## Create tables in the database

Create the tables in the databases
```console
make django_migrate compose=production.yml
```
## Create user account for administrative area

Create the administrator user in the database: 
```console
make django_createsuperuser compose=production.yml
```

## Initialize the application
```console
make up compose=production.yml
```

Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)
