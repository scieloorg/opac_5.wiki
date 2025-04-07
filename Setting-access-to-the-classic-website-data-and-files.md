_Translation: Lilian Calò, 04-Mar-2024_
Update: Development team, 07-Apr-2025

Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)

## Convertion of .mst and .xref files to .id

1. Access the main folder of your Classic SciELO server

2. Download the **classic_webiste_migration_tools** folder from GitHub:
   - Address: https://github.com/scieloorg/classic_webiste_migration_tools

3. This folder contains `new_platform/script/start.sh` that will convert the databases (binary files with .mst and .xrf extensions) into text files with .id extension

4. After running the program, you'll see a new folder called "new_platform/bases_for_upload" created in your website structure, alongside existing folders (bases, bases-work, proc, htdocs, etc.)

5. These new .id files contain the same information as the original databases, but in a format that can be accessed with read-only permission.

This process is important to prepare the migration of content from the classic SciELO website to a new platform.

## Creating access to classic website folders

Using `mount` command, create in the same folder you will install the upload application, a volume named `scielo` with a subfolder named `www`. 
For instance:

```
\-- home
      \-- upload application folder
      \-- scielo
            \-- www
```

In the container, the `/home/scielo/www` path will be identified as `/scielo_www`.

Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)
