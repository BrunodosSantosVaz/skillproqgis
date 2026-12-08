# Planejamento: plataforma web de mapas com QGIS

## 1. Contexto e objetivo
Aplicação corporativa para publicar na web mapas criados no QGIS Desktop. Primeiro em um servidor simulado no WSL (ambiente `develop`); depois em produção (`main`). Todo o código e a infraestrutura ficam no GitHub, com deploy automático.

## 2. Arquitetura
```
Navegador (Windows)
   │ HTTPS
Proxy (Caddy)  ── único contêiner com porta publicada
   ├─ app.gis.test  → Next.js (front + proxy autenticado do mapa)
   │                     └─ QGIS Server + Nginx → PostGIS
   └─ auth.gis.test → Keycloak → PostgreSQL (banco próprio)
```
| Contêiner | Função | Redes |
|---|---|---|
| proxy | HTTPS, cabeçalhos de segurança, limite de requisições | borda |
| web | Next.js, login OIDC, repassa WMS/WFS | borda, app |
| qgis | QGIS Server (mesma versão LTR do Desktop) + Nginx | app, dados |
| db | PostGIS (dados geográficos) | dados |
| keycloak / keycloak-db | Autenticação | borda, auth |
| migrate | Aplica migrações SQL e termina | dados |

## 3. Segurança de acesso
- O navegador nunca fala com o QGIS Server nem com o banco.
- Login Authorization Code + PKCE; tokens ficam no servidor; cookie `HttpOnly`, `Secure`, `SameSite`.
- A rota do mapa nega por padrão: papel do Keycloak → mapas, camadas e operações permitidas. `MAP` é definido pelo servidor; parâmetros fora da lista são recusados (inclusive `FILTER` livre).
- Usuários do banco separados: QGIS Server só leitura; migração com permissão de alteração; escrita (WFS-T) só se for aprovada depois.
- Keycloak: MFA para administradores, proteção contra força bruta, console de administração não exposto.
- Realm versionado no Git sem segredos nem usuários.

## 4. Repositório
```
apps/web/            Next.js
services/qgis/       Dockerfile, nginx, fontes e símbolos SVG
services/keycloak/   realm sem segredos
db/migrations/       SQL versionado (esquema, papéis)
maps/<nome>/         projeto .qgs, estilos, recursos
deploy/              compose.yaml, compose.dev.yaml, compose.prod.yaml, Caddyfile
scripts/             deploy, publicar mapa, backup, validações
docs/                arquitetura, decisões (ADR), runbooks, dados (LGPD)
.github/             workflows, CODEOWNERS, dependabot, modelo de PR
```

## 5. Do QGIS Desktop (Windows) até o servidor
1. PostgreSQL/PostGIS local no Windows, com o mesmo esquema (criado pelas mesmas migrações).
2. Desktop e servidor usam o **mesmo nome de serviço** no `pg_service.conf` (`gis`). O projeto não guarda endereço nem senha; muda só o arquivo de cada ambiente.
3. Salvar o projeto como `.qgs` (texto, permite ver diferenças) com caminhos relativos, em `maps/<nome>/`.
4. Um script `publicar-mapa.ps1` valida o projeto, cria a branch e envia para o PR.
5. A CI reprova: senha no projeto, caminho `C:\...`, conexão fora do serviço `gis`, camada que o servidor não consegue abrir.
6. Merge em `develop` → o mapa vai para o servidor junto com o código.

**Dados:** estrutura vai por migração. A carga de dados é separada do deploy de código: pacote gerado no Windows (`pg_dump` do esquema de dados), com checksum, importado por um comando explícito, com backup antes. Dados não entram no Git. Em produção, o desktop nunca conecta direto no banco.

## 6. Gitflow e deploy
```
feature/<n>-nome → PR → develop → deploy automático no WSL
develop → PR → main            → deploy em produção (futuro)
hotfix/<n>-nome → PR → main    → volta para develop
```
**No PR:** lint, tipos, testes, build, validação dos mapas, migrações do zero, Gitleaks, CodeQL, OSV-Scanner, Trivy.

**No merge em `develop`:**
1. Runner do GitHub constrói as imagens, publica no GHCR e gera SBOM.
2. Runner próprio no WSL baixa as imagens **por digest**.
3. Backup → migração → troca dos contêineres → teste de saúde.
4. Se falhar, volta à versão anterior (a migração não é desfeita; por isso migrações são compatíveis com a versão anterior).

**Produção:** promove as mesmas imagens já testadas, sem reconstruir.

## 7. Servidor simulado no WSL
- **Distro WSL dedicada** (ex.: Ubuntu LTS), separada da distro de trabalho, com systemd e Docker.
- No `/etc/wsl.conf` dessa distro, desligar montagem dos discos do Windows e `interop`.
- Memória: reservar 8 GB ou mais para o WSL no `.wslconfig`.
- Runner próprio com usuário exclusivo, só em repositório **privado**, usado apenas pelo job de deploy de `develop`; nunca em PR. Acesso ao Docker equivale a root, por isso a distro isolada.
- `app.gis.test` e `auth.gis.test` no arquivo `hosts` do Windows, certificado local do Caddy.
- Segredos em arquivo no servidor (permissão 600), fora do Git.
- O WSL precisa estar ligado para o deploy acontecer; configurar início junto com o Windows.

## 8. O que vem do big-bang
**Aproveitado:**
- Regras SEG-IA-01 a 05 (banco fora do navegador, autorização no backend, teste com dois usuários, sem segredos, limite de requisições).
- Actions fixadas por SHA, `permissions` mínimas, sem `pull_request_target` com código do PR.
- Imagens por digest, base fixada, usuário não-root, Trivy, SBOM.
- Secret scanning, proteção de branch, Dependabot, Conventional Commits, merge commit, runbooks de deploy e volta.

**Diferença importante:** no big-bang a `develop` só recebe código depois de publicado, e o teste é feito a partir de `release/*`. Seu fluxo faz deploy a cada merge em `develop`. Por isso, aproveitamos as práticas, **sem instalar a esteira dele**.

## 9. Etapas
| # | Entrega | Pronto quando |
|---|---|---|
| 0 | Repositório privado, branches, proteções, CI básica | PR sem CI verde não entra |
| 1 | Distro WSL, Docker, runner | Um merge de teste atualiza um "olá" no WSL |
| 2 | Proxy + PostGIS + migrações + QGIS Server | Mapa de exemplo responde só na rede interna |
| 3 | Keycloak e realm | Login e papéis funcionando |
| 4 | Next.js com mapa (MapLibre) e proxy autorizado | Usuário A não vê camada do usuário B |
| 5 | Fluxo de publicação do Desktop e carga de dados | Mapa feito no Windows aparece após o merge |
| 6 | Backup com restauração testada, logs, monitoramento | Restauração executada com sucesso |
| 7 | Produção | Mesmo digest promovido pela `main` |

## 10. Verificação de ponta a ponta
Alterar uma cor no QGIS Desktop → publicar → PR verde → merge em `develop` → conferir no navegador, logado. Depois: acesso sem login (401), sem permissão (403), excesso de tentativas (429), deploy com falha proposital (volta sozinho).

## 11. Decisões em aberto
1. Haverá edição de dados pela web? (assumido: não, somente consulta)
2. Qual a fonte oficial dos dados em produção? (assumido: carga controlada a partir do desktop)
3. Plano do GitHub e dono do repositório (conta pessoal ou organização). Em repositório privado, proteções de branch e aprovação em ambientes dependem do plano; conferir antes da etapa 0.
4. Onde será a produção e qual o domínio.
5. Há dados pessoais ou sensíveis nos mapas (LGPD)?
6. Memória disponível na máquina Windows.
