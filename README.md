<div align="center">

# 🗺️ Plataforma de Mapas

**Do QGIS Desktop ao navegador, com login e permissão.**<br>
Um guia passo a passo, conduzido por IA, para quem nunca fez isso.

![QGIS](https://img.shields.io/badge/QGIS-Server-589632?style=flat-square&logo=qgis&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-banco-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-front%20e%20back-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-login-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

[Começar](#-começar-em-3-passos) · [Trilha](#-a-trilha) · [Arquitetura](#-arquitetura) · [Segurança](docs/seguranca.md) · [Problemas](docs/problemas.md)

</div>

> [!IMPORTANT]
> Este repositório **não traz o sistema pronto**: traz o caminho para construí-lo. Os passos ainda não foram validados de ponta a ponta; se algo falhar, registre e ajuste o guia.

## 🚀 Começar em 3 passos

1. Baixe o repositório (botão **Code**) e abra a pasta no [Claude Code](https://claude.com/claude-code) ou em outra IA que leia `AGENTS.md`.
2. Pergunte: **"onde estou e qual o próximo passo?"**
3. Faça um passo por vez e marque em [PROGRESSO.md](PROGRESSO.md).

Sem IA? Siga a trilha abaixo, na ordem.

## 🧭 A trilha

| # | Passo | Skill | Ao terminar, você tem |
|:-:|---|---|---|
| 0 | [Visão geral e palavras difíceis](docs/00-visao-geral.md) | `guia` | O entendimento das peças |
| 1 | [Preparar o computador](docs/01-preparar-computador.md) | `preparar-computador` | Programas instalados |
| 2 | [GitHub e gitflow](docs/02-github-gitflow.md) | `github-gitflow` | Repositório protegido |
| 3 | [Subir local](docs/03-ambiente-local.md) | `subir-local` | Contêineres ligados |
| 4 | [Banco de dados](docs/04-banco.md) | `banco` | PostGIS com migrações |
| 5 | [Mapas e QGIS Server](docs/05-mapas-qgis.md) | `publicar-mapa` | Seu mapa no servidor |
| 6 | [Login](docs/06-keycloak.md) | `keycloak` | Usuários e papéis |
| 7 | [Front e back](docs/07-front-back.md) | `desenvolver` | Mapa na tela, com permissão |
| 8 | [WSL e deploy automático](docs/08-wsl-deploy.md) | `servidor-wsl` | Merge em `develop` publica |
| 9 | [Produção](docs/09-producao.md) | `producao` | Merge em `main` publica |

De apoio: [segurança](docs/seguranca.md) (`revisar-seguranca`), [problemas comuns](docs/problemas.md) (`resolver-problema`) e [decisões](docs/decisoes.md).

## 🏗️ Arquitetura

```mermaid
flowchart LR
  D[QGIS Desktop] -- Git e PR --> G[GitHub] -- deploy --> S
  U[Navegador] -- HTTPS --> P
  subgraph S[Servidor com Docker]
    P[Proxy] --> W[Next.js]
    P --> K[Keycloak] --> KB[(Banco do login)]
    W --> Q[QGIS Server] --> B[(PostGIS)]
  end
```

Detalhes em [docs/planejamento.md](docs/planejamento.md).

## 🌿 Gitflow

```mermaid
flowchart LR
  F[feature/*] -- PR --> DV[develop] -- automático --> W[WSL]
  DV -- PR --> M[main] -- automático --> PR[Produção]
```

## 🔁 O guia melhora com o uso

A IA anota erros e dificuldades em `MELHORIAS.md` (fica no seu computador). De ciclos em ciclos, ela mostra o que aprendeu e, **se você autorizar**, envia um PR para este repositório. Veja [CONTRIBUTING.md](CONTRIBUTING.md).

## 🛡️ Regras que não se quebram

- O navegador nunca acessa o banco nem o QGIS Server direto.
- Toda permissão é conferida no servidor, e negar é o padrão.
- Nenhuma senha no Git.
- Nada vai para produção sem a sua autorização.

<div align="center">
<sub>Boas práticas inspiradas no <a href="https://github.com/BrunodosSantosVaz/big-bang">Big Bang</a>.</sub>
</div>
