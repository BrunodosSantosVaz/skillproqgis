# 1. Preparar o computador

## Precisa de
- Windows 10 ou 11, **16 GB de RAM recomendados** (mínimo 8) e 30 GB livres.

## No Windows
1. **WSL com Ubuntu.** PowerShell como administrador: `wsl --install -d Ubuntu`. Reinicie.
2. **Memória do WSL.** Crie `C:\Users\<você>\.wslconfig`:
   ```
   [wsl2]
   memory=8GB
   ```
   Depois: `wsl --shutdown`.
3. **QGIS Desktop**, versão LTR (https://qgis.org). Anote a versão: o servidor usará a mesma série.
4. **PostgreSQL com PostGIS** (https://postgresql.org, PostGIS pelo Stack Builder).
5. **Git** (https://git-scm.com).

## No Ubuntu (WSL)
- Git, Docker Engine com Compose (https://docs.docker.com/engine/install/ubuntu/) e GitHub CLI (https://cli.github.com).
- Node.js LTS (para o site).

## Conferir
```bash
git --version; docker run --rm hello-world; docker compose version; gh auth status; node -v; free -h
```
Entrar no GitHub: `gh auth login`.
