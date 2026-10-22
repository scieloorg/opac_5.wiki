Update: Technology team, 09-22-2026

Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)

It is important to maintain the following backups in a storage outside the production server.

### OPAC
- Minio: ../minio/data
- Mongodb:
https://github.com/scieloorg/opac_5/wiki/How-to-update-opac_5-and-upload#how-to-create-a-backup-of-mongodb


### Upload
- Database: https://github.com/scieloorg/opac_5/wiki/How-to-update-opac_5-and-upload#make-a-database-backup-by-running-the-command
  * Backup files: ../scms_data
- Files: /var/lib/docker/volumes/upload_media


Back to [Table of Contents](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)