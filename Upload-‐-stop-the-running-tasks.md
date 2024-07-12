Update: Development team, 12-Jul-2024

Back to [Home - SciELO Publishing Platform Guide](https://github.com/scieloorg/opac_5/wiki/HOME-%E2%80%90-SciELO-Publishing-Platform-Guide)


```console
make django_shell compose=production.yml
```

```console
from config.celery_app import app
app.control.purge()
```