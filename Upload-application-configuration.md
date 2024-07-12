

## Access the upload.scielo.xxx
Access the address configured on the web server: https://upload.scielo.xxx/admin (address configured in Nginx).

<img width="185" alt="image" src="https://github.com/scieloorg/opac_5/assets/505143/dde50887-cc1d-43dd-9bf5-bd0093f0f651">

Figure 1. Menu

### Collections

1. Create a collection by going to Collections > Collections in the menu:

2. Fill in the collection acronym, e.g., scl, mex, chl, cri, cub etc. Consult https://articlemeta.scielo.org/api/v1/collection/identifiers/ (acron value)

### Websites

1. Go to the New Websites Configurations menu.

2. Fill in the SciELO website configuration data

- Collection (collection, record just created in the previous step)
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
- XML Post URI: URL for sending XML. `https://core.scielo.org/api/v2/pid/pid_provider/`
- Get Token URI: URL to obtain the token. `https://core.scielo.org/api/v2/auth/token/`
- API Username: API user. We will provide an username and password, by providing an impersonal e-mail
- API Password: API password
