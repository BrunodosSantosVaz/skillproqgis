# Problemas comuns
| Sintoma | Conferir |
|---|---|
| `Cannot connect to the Docker daemon` | `sudo systemctl start docker` |
| `permission denied` no Docker | Usuário no grupo `docker` (equivale a administrador); reabrir o terminal |
| Site não abre no Windows | Arquivo `hosts`, porta, `docker compose ps` |
| Aviso de certificado | Normal com certificado local; confie na CA do Caddy no Windows |
| Login volta com erro | URL de retorno e endereço do Keycloak iguais no navegador e no site |
| Mapa em branco | Logs do `qgis`; nome do serviço `gis`; permissão de leitura; extensão do mapa |
| Contêiner reiniciando ou lento | `free -h`; aumentar memória no `.wslconfig` |
| Deploy parado na fila | Distro do servidor ligada e runner ativo |

Ao pedir ajuda à IA, cole o comando e a mensagem de erro, **sem senhas**.
