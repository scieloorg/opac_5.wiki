- _Update: Development team, 07-Abr-2025_


# Special instructions to update Upload

**Only need to update Upload application which version is previous to v2.7.4**

This guide explains how to move files static from the host system to a docker volume, ensuring proper file permissions for the user running the service.

## 1. Create the Docker Volume
First, create a docker volume that will store static files:
```console
docker volume create upload_media
```

## 2. Transferer Files from the host to the volume
Use a temporary container based on the Alpine image to copy the files from the host directory (`.core/media`) to the newly created volume:
```console
docker run --rm \
  -v upload_media:/mnt/media \
  -v $(pwd)/core/media:/mnt/backup_media \
  alpine sh -c "cp -r /mnt/backup_media/* /mnt/media/"
```
## 3. Adjust File permissions for the Django user.
Since the files were copied using the host's default user, you may need to adjust their ownership so that the Docker service (e.g., `django`) can access them properly.

Run the following command in the container where the volume is mounted, replacing `upload_production_django` with the name of your container:
```console
docker exec -u 0 -it upload_production_django chown -R django:django /app/core/media
```