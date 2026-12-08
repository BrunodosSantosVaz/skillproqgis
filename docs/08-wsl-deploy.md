# 8. Servidor no WSL e deploy automático

## Servidor separado
1. Instale uma segunda distro só para o servidor (`wsl --list --online` mostra as opções; `wsl --install` com `--name` cria uma com outro nome).
2. Nela, `/etc/wsl.conf`:
   ```
   [boot]
   systemd=true
   [automount]
   enabled=false
   [interop]
   enabled=false
   ```
3. Instale Docker. Crie um usuário só para deploy e a pasta `/opt/mapas/dev` com o `.env` (permissão 600).

Esta distro usa as mesmas portas do ambiente local: desligue um antes de ligar o outro, ou use outra porta.

## Runner (quem executa o deploy)
No GitHub: *Settings → Actions → Runners → New self-hosted runner*. Siga os comandos da tela, com o rótulo `wsl-dev`, e instale como serviço.
- Só em repositório **privado**.
- Só o job de deploy usa esse runner; **nunca** jobs de PR.
- Quem acessa o Docker manda na máquina: por isso a distro isolada.

## Workflow `deploy-develop.yml`
Dispara em `push` na `develop`:
1. (runner do GitHub) construir imagens, enviar ao GHCR, guardar o digest.
2. (runner `wsl-dev`) backup → baixar por digest → migrar → trocar contêineres → testar saúde.
3. Se falhar, voltar à versão anterior (sem desfazer migração).

## Conferir
Um merge de teste aparece no navegador sem ninguém mexer no servidor. Um deploy quebrado de propósito volta sozinho.

O WSL precisa estar ligado; se estiver desligado, o deploy fica na fila.
