_Update: Development team, 30-Oct-2025_

Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)

# Install the OPAC

1. It is recommended that you create a user group and a specific user for the applications. Do not use the root user to avoid permission problems.
2. Create a folder named scielo.
```console
mkdir scielo
```

3. Open a terminal in the newly created folder and download GitHub’s opac_5 application. Access the link: https://github.com/scieloorg/opac_5/releases, check the latest version. E.g.: v5.5.2

```console
wget -O opac-v5.5.2.tar.gz https://github.com/scieloorg/opac_5/archive/refs/tags/v5.5.2.tar.gz
```

4. Extract the opac-v5.5.2.tar.gz file

```console
tar -xvf opac-v5.5.2.tar.gz
```

5. After extracting opac-v5.5.2.tar.gz file, a folder called opac_5-5.5.2 will be created. We recommend renaming it opac_5 to simplify access and organization:

```console
mv opac_5-5.5.2 opac_5
```

6. Enter the opac_5 folder that was created after the clone:

```console
cd opac_5
```

7. Set the env variables
```console
mv opac_5/.envs/.production-template opac_5/.envs/.production 
```

#### Importante: get all environment variable at: https://github.com/scieloorg/opac_5/tree/master/.envs/.production-template

8. Inside the opac_5 folder, run the following command to start the application using Docker and docker-compose. This command will upload the OPAC application services
```console
make up compose=docker-compose.yml
```

9. Ensure that the folder has the appropriate group and user and guarantee read, write and execute permissions for the group and user. Avoid using root:root. Use the make fix_perms to ensure the right permissions

```console
make fix_perms compose=docker-compose.yml
```

If have any permission problem use the command: 

```console
make check_perms compose=docker-compose.yml
```

to see the folders permissions.


Look: 

![Screenshot 2025-04-14 at 17 08 56](https://github.com/user-attachments/assets/f3691966-453f-46bd-adc9-a9927af2d0c2)


10. Configure nginx

After uploading the services, you can access the application via the configured address in nginx as the web server.

## Create user account for administrative area

Access the para container in command line mode

```console
make shell compose=docker-compose.yml
```

Reset the database 
```console
flask --app=opac/app.py reset_dbsql
```


Create a super user 
```console
flask --app=opac/app.py create_superuser
```

Access the restricted area http://www.scielo.xxx/admin (localhost:8000 or the address configured in Nginx).

Create a user with an impersonal email address to update the website's content. This information will be requested when configuring the Upload application.

Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)
