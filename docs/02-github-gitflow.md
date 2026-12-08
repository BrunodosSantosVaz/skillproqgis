# 2. GitHub e gitflow

## Criar o repositório do sistema (privado)
```bash
gh repo create <nome> --private --clone
cd <nome>
git switch -c main
echo "# <nome>" > README.md && git add . && git commit -m "chore: start project" && git push -u origin main
git switch -c develop && git push -u origin develop
```
Estrutura: veja a seção 4 do [planejamento](planejamento.md). Crie as pastas conforme cada passo precisar.

Primeiro arquivo, `.gitignore`: `.env*`, `!.env.example`, `node_modules/`, `.next/`, `*.dump`, `*.key`.

## O fluxo
```
feature/12-nome → PR → develop → publica no WSL
develop        → PR → main    → publica em produção
hotfix/13-nome → PR → main    → depois PR de main para develop
```
```bash
git switch develop && git pull
git switch -c feature/12-camada-escolas
# trabalhe
git add <arquivos> && git commit -m "feat: add schools layer"
git push -u origin HEAD
gh pr create --base develop
```
Commits: `feat`, `fix`, `docs`, `chore`, `test`. Juntar com *merge commit*.

## Proteções (Settings do repositório)
- Regra em `main` e `develop`: exigir PR e checks verdes; sem force push; sem apagar.
- Secret scanning com bloqueio de push; Dependabot.
- Em repositório privado, parte disso **depende do plano do GitHub**. Se a opção não aparecer, anote em `decisoes.md`; não presuma que está protegido.

## CI (`.github/workflows/ci.yml`)
Em todo PR: testes, build, migrações num banco vazio, conferência dos mapas e busca de segredos (Gitleaks).
Actions fixadas pelo SHA completo; `permissions: contents: read`; nunca `pull_request_target` rodando código do PR.

## Conferir
Um envio direto para `develop` é recusado e um PR de teste roda a CI.

Referência de boas práticas: https://github.com/BrunodosSantosVaz/big-bang
