
```console
make django_shell compose=production.yml
```

```console
from config.celery_app import app
app.control.purge()
```