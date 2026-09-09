
# Sincronização de notícias e press-releases (RQ Scheduler)

O OPAC importa **notícias** (SciELO em Perspectiva) e **press-releases** a partir de feeds RSS e grava nas coleções Mongo `news` e `pressrelease`. A home e a página do periódico apenas **leem** esses documentos.

Essa rotina substitui a DAG do Airflow `sync_external_content_to_website`.

**É necessário o container do scheduler** (`opac-rq-scheduler` / pod equivalente no Kubernetes), **sempre no ar**. Sem ele o cron não é registrado e o job **não dispara** no horário. Também são obrigatórios o worker `opac-rq-worker-sync-external` e o Redis. Com esses três no ar, a execução é automática: não é necessário rodar CLI no dia a dia.

## Quando os dados são coletados

Notícias e press-releases são coletados **juntos**, na mesma execução.

| | |
|---|---|
| **Dias** | Segunda, quarta e sexta |
| **Horário** | 12:00 (meio-dia) no **fuso do pod** do `opac-rq-scheduler` |
| **Cron** | `0 12 * * 1,3,5` (`OPAC_RSS_SYNC_CRON_STRING`) |
| **Frequência** | 3 vezes por semana (não é diário) |

Se o cluster estiver em **UTC** (comum no Kubernetes) e não houver `TZ=America/Sao_Paulo` no pod do scheduler, 12:00 UTC = **09:00 em Brasília**. Com `TZ=America/Sao_Paulo`, a coleta é **12:00 em Brasília**.

Não há coleta no terça, quinta, sábado, domingo nem nos demais horários, salvo execução manual.

Essa agenda **só vale se o container `opac-rq-scheduler` estiver rodando**. Ele registra o cron na subida (`setup_scheduler_tasks`) e, no horário, coloca o job na fila. Sem o scheduler, não há coleta automática.

---

## Origem dos dados

O job HTTP GET busca os feeds com User-Agent `SciELO-OPAC-RSS-Sync/1.0` (timeout 10s, retry via `fetch_data`).

### Notícias — SciELO em Perspectiva (`blog.scielo.org`)

Um feed por idioma da interface:

| Idioma | URL |
|---|---|
| Português (`pt_BR`) | https://blog.scielo.org/feed/ |
| Espanhol (`es`) | https://blog.scielo.org/es/feed/ |
| Inglês (`en`) | https://blog.scielo.org/en/feed/ |

Cada item do RSS vira um documento `News` (título, resumo, URL, idioma, data, `image_url`).

### Press-releases — SciELO em Perspectiva Press Releases (`pressreleases.scielo.org`)

Há um feed **por periódico current/público** e **por idioma**. O acrônimo do periódico entra na URL (`{1}`); o idioma entra em `{0}` (exceto o feed em português, que usa `/blog/category/{acrônimo}/feed/`):

| Idioma | Padrão da URL |
|---|---|
| Português (`pt_BR`) | `https://pressreleases.scielo.org/blog/category/{acrônimo}/feed/` |
| Espanhol (`es`) | `https://pressreleases.scielo.org/es/category/press-releases/{acrônimo}/feed/` |
| Inglês (`en`) | `https://pressreleases.scielo.org/en/category/press-releases/{acrônimo}/feed/` |

Exemplo para o periódico `aabc` em português: https://pressreleases.scielo.org/blog/category/aabc/feed/

Só entram periódicos com `is_public=True` e `current_status=current`. Cada item vira um `PressRelease` ligado ao periódico.

### Imagem

`image_url` vem, nesta ordem: `media:content` (último), enclosure de imagem, ou `<img src>` no HTML do resumo/conteúdo. Se não houver imagem, o site usa o fallback do template.

---

## Fluxo agendado

**Container obrigatório:** `opac-rq-scheduler`. Sem esse container o sync **não é agendado**.

Três peças precisam estar **sempre no ar**:

1. **`opac-rq-scheduler`** — registra o cron e enfileira o job (indispensável para o horário automático)
2. **`opac-rq-worker-sync-external`** — executa o job na fila `syncexternalcontent`
3. **Redis** — fila RQ e jobs do scheduler

```
blog.scielo.org / pressreleases.scielo.org
        │  RSS (HTTPS)
        ▼
opac-rq-scheduler          1. Na subida: registra o cron no Redis
        │                  2. No horário: enfileira sync_external_content
        ▼
fila RQ  syncexternalcontent
        │
        ▼
opac-rq-worker-sync-external   executa o job (timeout 3600s)
        │
        ▼
MongoDB  news / pressrelease
        │
        ▼
Home / periódico  +  e-mail (só se houver item novo)
```

### 1. Registro do cron

Na subida do pod/container do scheduler (`start_scheduler.sh`):

1. `flask --app opac.app setup_scheduler_tasks` apaga e recria os jobs das filas `mailing` e `syncexternalcontent`
2. Sobe o processo `rqscheduler`

O job de RSS aponta para a função `sync_external_content` (notícias **e** press-releases na mesma execução), nos dias e horário da seção **Quando os dados são coletados**.

O worker de mailing **não** consome `syncexternalcontent`. Sem o worker dedicado, o job entra na fila e **não executa**.

### 2. No horário

1. O `rqscheduler` coloca `sync_external_content` na fila `syncexternalcontent`
2. O worker `opac-rq-worker-sync-external` (`OPAC_RQ_WORKER_QUEUES=syncexternalcontent`) executa o job
3. Para cada feed: fetch → parse → **upsert por URL** (`entry.id`). Item que já existe é atualizado; URL nova é criada. **Não** apaga registros que sumiram do feed
4. HTTP >= 400 ou falha de parse: o feed é pulado; os demais seguem
5. Se houver notícia ou press-release **novo**, envia um e-mail HTML para `tecnologia@scielo.org` (configurável) com título, idioma, data e URL. Reexecução sem item novo **não** envia e-mail


### Onde conferir

Com login no admin:

- `/admin/scheduler` — job `sync_external_content` na fila `syncexternalcontent`

<img width="1323" height="582" alt="Screenshot 2026-09-09 at 08 26 38" src="https://github.com/user-attachments/assets/b0aa1e47-9c47-46ee-a633-51a6d7c59119" />

- `/admin/workers` — um worker ouvindo `syncexternalcontent`

<img width="1387" height="589" alt="Screenshot 2026-09-09 at 08 25 49" src="https://github.com/user-attachments/assets/90239845-4313-461b-b061-a2e7dc060df9" />


---

## Execução manual

Mesmo código do job agendado. Útil para smoke após deploy ou para não esperar o cron.

### Kubernetes

```bash
kubectl -n opac-br-new exec -it deploy/opac-br-rq-worker-sync-external-1 -- flask --app opac.app sync_rss_feeds
```

Ou no shell do pod:

```bash
flask --app opac.app sync_rss_feeds
```

WORKDIR da imagem: `/app`.

### Docker Compose (dev)

```bash
make sync_rss_feeds
make sync_rss_news
make sync_rss_press_releases
```

Equivalente no container `opac_webapp`:

```bash
flask --app opac.app sync_rss_feeds
flask --app opac.app sync_rss_news
flask --app opac.app sync_rss_press_releases
```

| Comando | O que faz |
|---|---|
| `sync_rss_feeds` | Notícias + press-releases (igual ao scheduler) |
| `sync_rss_news` | Só notícias |
| `sync_rss_press_releases` | Só press-releases |

Re-registrar ou limpar o cron (normalmente só na subida do scheduler):

```bash
flask --app opac.app setup_scheduler_tasks
flask --app opac.app clear_scheduler_tasks
```

---

## Variáveis de ambiente

| Variável | Default | Função |
|---|---|---|
| `OPAC_RSS_SYNC_CRON_STRING` | `0 12 * * 1,3,5` | Horário do job |
| `OPAC_RSS_SYNC_SCHEDULER_TIMEOUT` | `3600` | Timeout do job (s) |
| `OPAC_RSS_SYNC_QUEUE_NAME` | `syncexternalcontent` | Nome da fila RQ |
| `OPAC_RQ_WORKER_QUEUES` | `mailing` | Filas que o **worker** escuta (no pod de sync: `syncexternalcontent`) |
| `OPAC_RSS_SYNC_NOTIFICATION_ENABLED` | `True` | Liga/desliga o e-mail |
| `OPAC_RSS_SYNC_NOTIFICATION_RECIPIENTS` | `tecnologia@scielo.org` | Destinatários (lista separada por vírgula) |

Template: `.envs/.production-template/.redis`.

---

