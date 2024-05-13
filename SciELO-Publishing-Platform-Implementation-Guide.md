_Translation: Lilian Calò, 04-Mar-2024_

# What is this document?
The purpose of this document is to present the procedures for installing and configuring the Site and Upload applications in the production environment using Docker with the Rocky Linux 9.3 operating system.

The Site and Upload applications are part of the [SciELO methodological platform renewal project 2023-2025](https://docs.google.com/document/d/1AxBrYairqbRh3_AO6NSaH1su1UapxExb6FQWX33_sco/edit#heading=h.caeye0gfi8qx).

<img width="600"  alt="Mind map of the applications and modules of the new platform" src="https://github.com/scieloorg/opac_5/assets/505143/5f10fdbf-135c-4e6c-b188-6d49213c26d6">

Figure 1. Applications and modules of the new platform

<img height="600" alt="Mind map or the technologies adopted by the new platform" src="https://github.com/scieloorg/opac_5/assets/505143/41e47758-a90c-4039-a5d9-9122c553ede2">

Figure 2. Technologies adopted by the new platform 


# Before starting

The prerequisites for installing the Site (opac) and Upload application are highly related to the number of articles in the collection. The amount of space is estimated based on the number of articles. The number of requests and simultaneous user accesses should be used to define the amount of processors and memory.

## To OPAC 
### Minimum
- At least 50 GB of disk space to store MongoDB and MinIO data.
- At least 1 GB of memory to run the containers.
- At least one processor with 64-bit architecture.

### Ideal
- 4 GB to run the containers.
- 4 processors with 64-bit architecture.

### Hard disk
- On average, 1 Gb for 10,000 articles for the MongoDB database.
- Space for other files, such as temporary files, access logs and others.

## To Upload
### Minimum
- At least 2 GB of memory to run the containers.
- At least two processors with 64-bit architecture.

### Ideal
- At least 4 GB of memory to run the containers.
- At least 4 processors with 64-bit architecture.

### Hard disk
Estimated total of 50 Gb for 10,000 articles:
- migrated files: check the space used in htdocs/img, bases/xml, bases/pdf, bases/translation. On average, 20 Gb for 10,000 articles;
- new files and their versions: on average, 20 Gb for 10,000 articles;
- Postgres database: on average, 10 Gb for 10,000 articles;
- MinIO: check the space used in htdocs/img, bases/xml, bases/pdf, bases/translation. On average, 20 Gb for 10,000 articles;
- other files, such as temporary files, original zip packages and others.

## Other prerequisites
- hub.docker.com account
- email preferably impersonal for use of the APIs, mainly because it is not possible to have duplicate emails registered in the system
- to have an email server / service
- conversion of databases, i.e. binary files with .mst and .xrf extensions, to text files with .id extension 
- access to the classic website folders (bases/xml, bases/pdf, bases/translation, bases-work/*, serial) with reading permission. Read '[Creating access to classic website folders](https://github.com/scieloorg/opac_5/wiki/SciELO-Publishing-Platform-Implementation-Guide/#creating-access-to-classic-website-folders)' 
- Linux server with utilities:
 - Makefile: to start the application. The Makefile simplifies the execution of various Docker and docker-compose commands, which makes the application startup process faster and less prone to errors.
 - Docker and Docker-compose: Docker ensures the operational consistency of the application in different environments by packaging applications in isolated containers. Docker-Compose, in turn, is used to define and manage the execution of these containers. The settings required for this are detailed in a file called docker-compose.yml.
 - git: 

## Installing the prerequisites
1. Update the operating system
```console
sudo dnf update
sudo dnf install -y dnf-plugins-core
```

2. Update the certificates
```console
sudo dnf upgrade ca-certificates
```

3. Install docker 
```console
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

```console
sudo dnf install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

```console
sudo systemctl start docker
```

```console
sudo systemctl enable docker
```

```console
sudo usermod -aG docker $USER
```

4. Install git 
```console
sudo dnf install git 
```


## Converting .mst and .xref files to .id
On the classic website server, install the new_platform folder (https://github.com/scieloorg/classic_webiste_migration_tools) which contains a script to convert the databases into text files whose extension is .id, so that the contents of the classic website can be accessed with read permission. The result of this procedure will generate the new_platform/bases_for_upload folder in the classic website structure, along with the bases, bases-work, proc, htdocs etc. folders.
Convert the binary files of the classic website's databases whose extensions are .mst and .xrf to files with the extension .id.


## Creating access to classic website folders

Using mount command, create in the same folder you will install the upload application, a volume named `scielo` with a subfolder named `www`. 
For instance:

```
\-- home
      \-- upload application folder
      \-- scielo
            \-- www
```

In the container, the `/home/scielo/www` path will be identified as `/scielo_www`.


# SciELO website
Code repository: https://github.com/scieloorg/opac_5

The SciELO OPAC application uses the following technologies:

### Web Interface 
A web interface developed using Python, HTML, Javascript and CSS, we are using a framework in Python called Flask, more information about this framework is available at https://flask.palletsprojects.com/en/3.0.x/ 

### Database

The database used is a non-relational database called MongoDB (https://www.mongodb.com/). Its main characteristic is that it is documental, storing data in a JSON structure, so there are no relational restrictions as there are with relational databases.


## Setting up OPAC
1. It is recommended that you create a user group and a specific user for the applications. Do not use the root user to avoid permission problems.
2. Create a folder named opac_5.
```console
mkdir opac_5
```

3. Open a terminal in the newly created folder and download GitHub’s opac_5 application. Access the link: https://github.com/scieloorg/opac_5/releases, check the latest version.

```console
wget https://api.github.com/repos/scieloorg/opac_5/zipball -O opac_latest.zip
```

4. Unzip the opac_latest.zip file

```console
unzip opac_latest.zip
```

5. After unzipping the opac_latest.zip file, a folder called opac_latest will be created. We recommend renaming it opac_5 to simplify access and organization:

```console
mv scieloorg-opac_5-xxxxxxx opac_5
```

6. Enter the opac_5 folder that was created after the clone:

```console
cd opac_5
```

7. Ensure that the folder has the appropriate group and user and guarantee read, write and execute permissions for the group and user. Avoid using root:root.

```console
sudo chown -R user:group .
```

```console
sudo chmod 775 -R .
```

8. Inside the opac_5 folder, run the following command to start the application using Docker and docker-compose. This command will upload the OPAC application services
```console
docker-compose -f docker-compose.yml up -d
```

9. Configure nginx

After uploading the services, you can access the application via the configured address in nginx as the web server.

10. Create user account for administrative area

Access the para container in command line mode

```console
docker exec -ti opac_webapp_prod sh
```

Reset the database 
```console
flask --app=opac/app.py reset_dbsql
```


Create a super user 
```console
flask --app=opac/app.py create_superuser
```

Access the restricted area http://localhost:8000/admin or the address configured in Nginx.

Create a user with an impersonal email address to update the website's content. This information will be requested when configuring the Upload application.


# Upload application

Code repository: https://github.com/scieloorg/scms-upload
System to support the flow of migration, entry, publication of articles on the quality control website and the public website.


## Upload installation
1. It is recommended that you create a new user group and a specific user for the applications. Do not use the root user to avoid permission problems.
2. Create a (new) folder called upload.
```console
mkdir upload 
```

3. Open a terminal in the newly created folder and download the application upload from GitHub. Access the link https://github.com/scieloorg/scms-upload/releases, check the latest version.
```console
#  (link for the latest version) 
wget https://api.github.com/repos/scieloorg/scms-upload/zipball -O upload_latest.zip
```
4. Unzip the upload_latest.zip file
```console
unzip upload_latest.zip
```

5. After unzipping the upload_latest.zip file, a folder called scieloorg-scms-upload-xxxxxxx will be created

6. Copy the content of scieloorg-scms-upload-xxxxxxx into the existing upload folder.

7. The scieloorg-scms-upload-xxxxxxx must be change to the name that was created in file system, example `scieloorg-scms-upload-xxxxxxx` can the `scieloorg-scms-upload-e0ecad2`, you can see the final number after the unzip. 

```console
cp -r scieloorg-scms-upload-xxxxxxx/* upload

```

```console
rm -rf scieloorg-scms-upload-xxxxxxx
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
sudo chown -R user:group
sudo chmod 775 -R .
```

10. To update the upload, just perform the build again.

```console
make build_no_cache compose=production.yml
```

## MinIO configuration
**MinIO** is a web application to store image, pdf, xml and other files in the cloud.

1. Create the file corresponding to .envs/.production/.minio, completing the variables

```
MINIO_ROOT_USER=
MINIO_ROOT_PASSWORD=
```

2. Create the access keys for the Restful API. To do it, go to http://localhost:9001, enter the user and password configured in the .envs/.production/.minio file. The access keys will be used to configure the Upload application.

<img alt="image" src="https://github.com/scieloorg/opac_5/assets/505143/b007bc03-3442-449c-a8a5-873b30b23ee6">

Figure 3.Configuring access keys in Minio version/minio:RELEASE.2022-09-17T00-09-45Z

<img alt="image" src="https://github.com/scieloorg/opac_5/assets/505143/e98976ae-cb01-4f6e-877e-27d5e6c396b6">

Figure 4. Configuring access keys in Latest version (not working yet)

3. Add MinIO in the web server configuration (nginx), i.e., MinIO must be accessible as a web application to provide the XML, PDF and images. This address will be used at Upload configuration.

## E-mail service configuration
Create the file .envs/.production/.django, using as a model https://github.com/scieloorg/scms-upload/blob/main/.envs/.production/.django, and completing the variables in the `EMAIL section`


## Database configuration
Create the file .envs/.production/.postgres, using as a model https://github.com/scieloorg/scms-upload/blob/main/.envs/.production/.postgres

## Building the Upload application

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

## Configuring Nginx

Configure the web server according to the sections on Configuring Nginx
Access the application. 


## Access the upload.scielo.xxx
Access the address configured on the web server: http://localhost:8000 or the address configured in Nginx.


## Configuring the Upload application

<img width="185" alt="image" src="https://github.com/scieloorg/opac_5/assets/505143/dde50887-cc1d-43dd-9bf5-bd0093f0f651">

Figure 5. Menu

### Collections

1. Create a collection by going to Collections > Collections in the menu:

2. Fill in the collection acronym, e.g., scl, mex, chl, cri, cub etc. Consult https://articlemeta.scielo.org/api/v1/collection/identifiers/ (acron value)

### Websites

1. Go to the New Websites Configurations menu.

2. Fill in the SciELO website configuration data
- Collection: collection, record just created in the previous step
- Website URL: domain of the new website (QA or public website)
- Purpose: selects between QA site or public website 
- Article API URL: URL to the website's API for depositing articles 
- Issue API URL:  URL to the website's API for depositing issues
- Journal API URL:  URL to the website's API for depositing journals
- Get token API URL: URL to get authorization token for website API 
- Api username: Username to obtain token (Must be created by the public website's administrative area (opac_5))
- Api password: User password to obtain token


Example values for the New Websites Configurations fields:

```
- Collection: cri
- Website URL: "http://qa.scielo.xxx"
- Purpose: "QA"
- Article API URL: "http://qa.scielo.xxx/api/v1/article"
- Issue API URL: "http://qa.scielo.xxx/api/v1/issue"
- Journal API URL: "http://qa.scielo.xxx/api/v1/journal"
- Get token API URL: "http://qa.scielo.xxx/api/v1/auth"
- Api username: "api@scielo.xxx"
- Api password: "api"
- enabled: false
```

### Files Storage (MinIO)

1. Go to the Files Storage (MinIO) settings menu 

2. Fill in the Files Storage configuration data
- Name: Give a name to identify this minio website
- URL: However, if MinIO is as a service in the container stack, complete with the address configured in the web server (nginx)
- Bucket root: Bucket name, e.g., scielo
- Bucket app subdir: Subfolder for the bucket, e.g., website
- Access key: Access key for File Storage  (created according to Minio’s procedure)
- Secret key: Secret key for File Storage (created according to Minio’s procedure)
- Secure: not checked (if it is still without SSL configuration); checked (with SSL configuration is already done); 

### Classic website configuration

1. Go to the Classic website configurations menu
2. Map each of the classic website folders mentioned below. Read '[Creating access to classic website folders](https://github.com/scieloorg/opac_5/wiki/SciELO-Publishing-Platform-Implementation-Guide/#creating-access-to-classic-website-folders)' 
3. Fill in the Website configuration data. Note `/scielo_www` corresponds to `scielo/www` (path to classic website folders).
- Collection: Name of the collection 
- Title path: Website path to Title (/scielo_www/new_platform/bases_for_upload/title.id)
- Issue path: Website path to Issue (/scielo_www/new_platform/bases_for_upload/issue.id)
- Serial path: Website path to Serial (/scielo_www/new_platform/bases_for_upload/serial)
- Cisis path: Website path to Cisis (this will become unnecessary with the existence of .id files)
- Bases work path: Website path to the Bases folder (/scielo_www/new_platform/bases_for_upload/bases-work)
- Bases pdf path: Website path to the PDF folder (/scielo_www/bases/pdf)
- Bases translation path: Website path to the translation folder (/scielo_www/bases/translation)
- Bases XML path: Website path to the XML folder (/scielo_www/bases/xml)
- Htdocs img revistas path: Website path to images (/scielo_www/htdocs/img/revistas)

**Note:** The `*.id` files are the databases files from classic website which were converted from `*.mst` and `*.xrf` files.


## Pid Provider configuration
1. Access the Pid Provider config menu
2. Fill in the configuration data for the Pid Provider to be supplied for each collection and the specific user 
- XML Post URI: URL for sending XML. `http://core.scielo.org/api/v2/pid/pid_provider/`
- Get Token URI: URL to obtain the token. `http://core.scielo.org/api/v2/auth/token/`
- API Username: API user. We will provide an username and password, by providing an impersonal e-mail
- API Password: API password


## Monitoring container executions

```console
docker logs container_name -f –tail 200
```

This command can be applied to all container names:
- upload_production_celerybeat
- upload_production_celeryworker
- upload_production_django
- upload_production_flower
- upload_production_minio
- upload_production_postgres
- upload_production_redis


## Start task

Once everything is set up, create the start task which will create all the tasks that will carry out the migration and publication:
1. Go to the menu item Task > Periodic Tasks
2. Click on Add Periodic task 
3. Create a task called Start
3. The task name field must contain the value: bigbang.tasks.task_start 
4. Add a schedule in the field: Crontab Schedule
5. In the Keyword Arguments field, add the value: `{"enable": false}`. With this value, the tasks have to be executed manually. With `{"enable": true}`, the tasks are expected to run automatically at the scheduled time. Initially we'll use `{"enable": false}`
6. Click on "Run" button, to execute the start task and get all the tasks created


## Execution of migration and publication tasks
1. Go to Tasks > Periodic Tasks
2. Perform the tasks in the sequence indicated in this document:

### migrate_title_databases task
- Dependency: access to classic website database folders
- Objective: to obtain the journal records from the classic website database and insert them into the new system 
- Follow-up: Consult the logs of the celeryworker container

#### Result
* Consult the Migration > Migrated Journals menu
* Consult the Processing menu > Journal Proc
* Check the columns and status filters 
* Check the 'Events newest to oldest' tab (since v2.3.0) | 'Result' tab (previous releases)
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.

### migrate_issue_databases task
- Dependency: access to the classic website's base folders
- Objective: to obtain the issue records from the classic website database and insert them into the new system 
- Follow-up: Consult the logs of the celeryworker container

#### Result
* Consult the Migration > Migrated Issues menu
* Go to Processing menu > Issue Proc
* Check the columns and status filters 
* Check the 'Events newest to oldest' tab (since v2.3.0) | 'Result' tab (previous releases)
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.

### create_or_update_journals task
- Dependency: migrate_title_databases task successfully completed
- Objective: to create the records with journal data from the migrated data
Follow-up: Consult the logs of the celeryworker container

#### Result
- Consult the Journals > Journals menu
* Consult the Processing menu > Journal Proc
* Check the columns and status filters 
* Check the 'Events newest to oldest' tab (since v2.3.0) | 'Result' tab (previous releases)
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.

### create_or_update_issues task
- Dependency: migrate_issue_databases task successfully completed
- Objective: to create the records with issue data from the migrated data
Follow-up: Consult the logs of the celeryworker container

#### Result
- Go to the Issues > Issues menu
* Go to the Processing menu > Issue Proc
* Check the columns and status filters 
* Check the 'Events newest to oldest' tab (since v2.3.0) | 'Result' tab (previous releases)
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.

### publish_journals task
- Dependency: create_or_update_journals task successfully completed
- Objective: Publish journal data on the quality assurance (QA) website
Interaction: new website
- Follow-up: Consult the logs of the celeryworker container

#### Result
* Consult the quality assurance (QA) website
* Go to Processing menu > Journal Proc
* Check the columns and status filters 
* Check the 'Events newest to oldest' tab (since v2.3.0) | 'Result' tab (previous releases)
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.

### publish_issues task
- Dependency:  create_or_update_issues task successfully completed 
- Goal: Publish issue data on the quality assurance (QA) website
Interaction: new website
- Follow-up: Consult the logs of celeryworker container

#### Result
* Consult the quality assurance (QA) website
* Go to the Processing menu > Issue Proc
* Check the columns and status filters 
* See the Result tab
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.
 
### task_migrate_document_records task
- Dependency: create_or_update_issues task successfully completed and access to the folders on the classic website
- Objective: Obtain the article records from the classic website and store them in the new system. Consider adding `journal_acron` and/or `publication_year` parameters to execute it for a smaller amount. E.g.: `{"journal_acron": "xyz", "publication_year": "2013"}`, `{"journal_acron": "xyz"}`, `{"publication_year": "2013"}`
- Follow-up: Consult the logs of the celeryworker container

#### Result

* Consult the Migration > Migrated Article menu
* Although the migrated content of this task belongs to the articles, the status record is made in Issue Processing because the content is located in the issue folders.
* Go to the Processing menu > Issue Proc
* Check the columns and status filters 
* Go to the Result tab
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.

### task_migrate_document_files task
- Dependency: create_or_update_issues task successfully completed and access to the folders of the - classic website
- Objective: Obtain the article files (pdf, xml, translation, img/reviews) from the classic website and store them in the new system. Consider adding `journal_acron` and/or `publication_year` parameters to execute it for a smaller amount. E.g.: `{"journal_acron": "xyz", "publication_year": "2013"}`, `{"journal_acron": "xyz"}`, `{"publication_year": "2013"}`
- Follow-up: Consult the logs of the celeryworker container

#### Result

* Consult the Migration > Migrated Files menu
* Although the migrated content of this task belongs to the articles, the status record is made in Issue Processing because the content is located in the issue folders.
* Go to the Processing menu > Issue Proc
* Check the columns and status filters 
* Check the 'Events newest to oldest' tab (since v2.3.0) | 'Result' tab (previous releases)
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.

### get_xmls task
- Dependency:  task_migrate_document_files task successfully completed
- Objective: Obtain the native XML or generate the XML from the article data and the files migrated from the translations folders.
- Follow-up: Consult the logs of the celeryworker container

#### Result
* Consult the Processing menu > XML from HTML
* Consult the Processing menu > Article Proc
* Check the columns and status filters 
* Check the 'Events newest to oldest' tab (since v2.3.0) | 'Result' tab (previous releases)
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.

### generate_sps_packages task
- Dependency: get_xmls task successfully completed
- Objective: Get the XML and other migrated files and create an SPS package for each article. 
Interaction: core.scielo.org and minio.scielo.xxx (minio of the collection's domain)
- Follow-up: Consult the celeryworker container logs

#### Result
* Consult the Processing menu > SPS Packages
* Go to Processing menu > Article Proc
* Check the columns and status filters 
* Consult the Result tab
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.

### create_or_update_articles task
- Dependency: generate_sps_packages task successfully completed 
- Objective: to create the records with article data from the XMLs
Follow-up: Consult the logs of the celeryworker container

#### Result
- Consult the Articles menu > Articles
* Go to Processing menu > Article Proc
* Check the columns and status filters 
* Check the 'Events newest to oldest' tab (since v2.3.0) | 'Result' tab (previous releases)
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.

### publish_articles task
- Dependency: create_or_update_articles task successfully completed 
- Goal: Publish the articles on the new website
Follow-up: Consult the logs of the celeryworker container

#### Result
- Consult the new website
* Go to Processing menu > Article Proc
* Check the columns and status filters 
* Check the 'Events newest to oldest' tab (since v2.3.0) | 'Result' tab (previous releases)
* Check that all the migration steps have been recorded.
* Consult the Unexpected E... menu to identify unexpected problems. In this case, send an e-mail reporting the problem.

**Note:** in all listings, the column headings can be clicked to reorder the list by column.

# What to backup
OPAC
- ...


Upload
- Database: ../scms_data
- Files: ./core/media
- Minio: ../minio/data

# Nginx configuration
## Configuring Nginx for OPAC and Upload on the same machine
… (to do)
## Configuring Nginx for OPAC and Upload on different machines
## Configuring Nginx for OPAC 

1. To make the necessary settings for the OPAC production environment, the domain must be configured in the Nginx configuration file.

Nginx configuration file, located in the opac_5/nginx/conf.d/opac.conf path:

```
upstream opac_br {
   least_conn;
   ip_hash;
   server opac_webapp_prod:8000;
}

server {
   listen 80;
   listen [::]:80;
   server_name opac;

   location / {
       proxy_set_header Host $host;
       proxy_set_header X-Forwarded-Proto $scheme;
       proxy_set_header X-Forwarded-Port $server_port;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_pass http://opac_br;
       proxy_http_version 1.1;
       proxy_read_timeout 900s;
       proxy_redirect      off;
       client_max_body_size       1000m;
       client_body_buffer_size     128k;
       allow all;
   }
   gzip on;
   access_log /var/log/nginx/opac-access.log;
   error_log /var/log/nginx/opac-error.log warn;
}
```

Note that in the definition of the server_name attribute the value OPAC is set, this is the name that nginx is serving, if you need to define a domain you should change this value, for example for SciELO Cuba you should enter the value: http://scielo.sld.cu/ 

IMPORTANT: This configuration does not take into account the SSL configuration.
Configuring Nginx for Upload

IMPORTANT: This configuration does not take into account the SSL configuration and this Upload configuration using Nginx is for the case of a dedicated server for Upload. 

To make the necessary settings for the Upload production environment, the domain must be configured in the Nginx configuration file.

Nginx configuration file, located in the 
scms-upload/nginx/conf.d/upload.conf path:

```
upstream upload_up {
   least_conn;
   ip_hash;
   server upload_production_django:8000;
}

server {
   listen 80;
   listen [::]:80;
   server_name upload;

   location / {
       proxy_set_header Host $host;
       proxy_set_header X-Forwarded-Proto $scheme;
       proxy_set_header X-Forwarded-Port $server_port;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_pass http://upload_up;
       proxy_http_version 1.1;
       proxy_read_timeout 900s;
       proxy_redirect      off;
       client_max_body_size       1000m;
       client_body_buffer_size     128k;
       allow all;
   }
   gzip on;
   access_log /var/log/nginx/upload-access.log;
   error_log /var/log/nginx/upload-error.log warn;
}
```

Notice that in the definition of the server_name attribute the value upload is set, this is the name that nginx is serving, if you need to define a domain you should change this value, for example for Upload Cuba you should enter the value http://upload.scielo.sld.cu/ 
