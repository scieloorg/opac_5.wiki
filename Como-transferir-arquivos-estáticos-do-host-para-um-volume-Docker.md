Este guia descreve como mover arquivos estáticos do sistema host para um volume Docker, garantindo que as permissões estejam corretamente configuradas para o usuário que roda o serviço (neste exemplo, o usuário django).

## 1. Criar o volume Docker
Primeiro, crie um volume Docker que servirá como destino dos arquivos estáticos:

```console
docker volume create upload_media
```

## 2. Transferir os arquivos do host para o volume
Utilize um container temporário baseado na imagem Alpine para copiar os arquivos do diretório local do host (./core/media) para o volume recém-criado:
```console
docker run --rm \
  -v upload_media:/mnt/media \
  -v $(pwd)/core/media:/mnt/backup_media \
  alpine sh -c "cp -r /mnt/backup_media/* /mnt/media/"
```
## 3. Ajustar permissões dos arquivos no volume
Como os arquivos foram copiados com o usuário padrão do host, pode ser necessário ajustar suas permissões para que o serviço Docker (ex: django) possa acessá-los corretamente.

Execute o comando abaixo no container onde o volume está montado, substituindo upload_production_django pelo nome do seu container:
```console
docker exec -u 0 -it upload_production_django chown -R django:django /app/core/media
```