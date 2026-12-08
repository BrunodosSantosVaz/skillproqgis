# 5. Mapas: do QGIS Desktop ao servidor

## Uma vez: arquivo de serviço
No Windows, `pg_service.conf` (variável de ambiente `PGSERVICEFILE` apontando para ele):
```
[gis]
host=localhost
port=5432
dbname=<banco local>
user=<usuário>
```
A senha fica no `pgpass.conf` do Windows. No servidor há outro arquivo com o **mesmo nome `gis`**, apontando para o contêiner `db` com `qgis_leitor`.

## Para cada mapa
1. No QGIS, conecte o PostGIS **pelo serviço `gis`**. Não salve usuário nem senha no projeto.
2. Estilize as camadas.
3. Propriedades do projeto: caminhos **relativos**; aba *QGIS Server*: título e WMS.
4. Salve como `maps/<nome>/projeto.qgs` (não `.qgz`, para ver as diferenças).
5. Crie `maps/<nome>/acesso.json` com quem vê cada camada:
   ```json
   {"titulo":"Escolas","camadas":[{"nome":"escolas","papeis":["mapa-leitor","mapa-admin"]}]}
   ```
6. Branch, commit e PR para `develop`.

## Antes do PR, conferir
- [ ] Nenhum `password=` no `.qgs`
- [ ] Nenhum caminho `C:\`
- [ ] Todas as conexões usam `service='gis'`
- [ ] Fontes e ícones usados também existem na imagem do servidor

## Conferir no servidor
De dentro da rede interna, `GetCapabilities` lista as camadas e `GetMap` devolve uma imagem.
