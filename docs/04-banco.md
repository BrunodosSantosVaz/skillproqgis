# 4. Banco de dados

## Papéis
| Usuário | Pode | Usado por |
|---|---|---|
| postgres | tudo | só administração |
| migrador | mudar o esquema `gis` | migrações |
| qgis_leitor | só ler `gis` | QGIS Server |

Na criação do banco: extensão `postgis`, esquema `gis`, os papéis e `alter default privileges` para o leitor.

## Migrações
Arquivos em `db/migrations/`, numerados, aplicados por uma ferramenta (sugestão: dbmate).
- Nunca edite uma migração já publicada: crie outra.
- Cada uma deve funcionar com a versão anterior do site (primeiro acrescenta, depois remove), para permitir voltar.

## Mesmo esquema no Windows
Aplique as mesmas migrações no PostgreSQL local do Windows.

## Dados
Dados não vão para o Git. Para levar do Windows ao servidor:
```
pg_dump -Fc --data-only --schema=gis -f dados.dump <banco>
```
Gere o checksum, copie para o servidor, **faça backup**, importe numa transação.

## Backup
`pg_dump -Fc` dos dois bancos. Backup só vale depois de **restaurado em um banco de teste**.

## Conferir
Com `qgis_leitor`, um `select` funciona e um `insert` é recusado.
