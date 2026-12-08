# 3. Subir local

## O que criar
`deploy/compose.yaml` com os serviços:

| Serviço | Imagem | Porta no seu PC | Redes |
|---|---|---|---|
| proxy | Caddy | 443 (só 127.0.0.1) | borda |
| web | sua (Next.js) | nenhuma | borda, app |
| qgis | imagem de QGIS Server da mesma série do Desktop | nenhuma | app, dados |
| db | postgis/postgis | nenhuma | dados |
| keycloak | quay.io/keycloak/keycloak | nenhuma | borda, auth |
| keycloak-db | postgres | nenhuma | auth |

Redes `app`, `dados` e `auth` com `internal: true`.

Comece pequeno: **primeiro só o `db`**, depois acrescente um serviço por passo.

## Segredos
- `deploy/.env.example` vai para o Git, com nomes e sem valores.
- `deploy/.env` fica fora do Git. Gere cada senha com `openssl rand -hex 24`.

## Nomes locais
No Windows, como administrador, em `C:\Windows\System32\drivers\etc\hosts`:
```
127.0.0.1 app.gis.test auth.gis.test
```
Use `tls internal` no Caddy. O site (dentro do contêiner) também precisa confiar nesse certificado para falar com o login.

## Comandos do dia a dia
```bash
cd deploy
docker compose up -d        # ligar
docker compose ps           # ver estado
docker compose logs -f db   # ver registros
docker compose stop         # desligar sem perder dados
```
`docker compose down -v` **apaga os bancos**.

## Conferir
`docker compose ps` mostra tudo saudável, e só o proxy publica porta.
