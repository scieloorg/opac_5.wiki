Update: Migration team, 15-Jul-2025

Back to [Home - SciELO Publishing Platform Guide](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)

**1. Stop Redis and Celery Worker containers**

```console
docker compose -f production.yml stop redis celeryworker
```

**2. Access Django container Shell**

```console
make django_shell compose=production.yml
```

**3. Purge tasks from queue**

```console
from config.celery_app import app
app.control.purge()
```