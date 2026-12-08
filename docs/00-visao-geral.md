# 0. Visão geral
Você desenha o mapa no **QGIS Desktop** (Windows). Ele vai para um servidor que o mostra no navegador, só para quem tem permissão.

```
Navegador → Proxy → Site (Next.js) → QGIS Server → Banco (PostGIS)
                 └→ Login (Keycloak) → Banco do login
```

| Palavra | Em português simples |
|---|---|
| WSL | Um Linux dentro do Windows |
| Contêiner (Docker) | Uma caixa que roda um programa com tudo o que ele precisa |
| Compose | Arquivo que liga várias caixas juntas |
| Repositório | Pasta do projeto com histórico, guardada no GitHub |
| Branch | Uma linha de trabalho separada |
| PR (pull request) | Pedido para juntar seu trabalho, com conferência |
| Deploy | Colocar a versão nova no ar |
| Migração | Arquivo que muda a estrutura do banco, em ordem |
| Segredo | Senha ou chave; nunca vai para o Git |

## Três ambientes
| Ambiente | Onde | Quando atualiza |
|---|---|---|
| Local | Seu computador | Quando você manda |
| Desenvolvimento | Distro WSL separada, imitando o servidor | Merge em `develop` |
| Produção | Servidor real (futuro) | Merge em `main` |
