# Conferência de segurança
- [ ] Só o proxy publica porta
- [ ] Banco e QGIS Server em redes internas
- [ ] Nenhum segredo no Git (Gitleaks) nem no pacote do front
- [ ] 401 sem login, 403 sem permissão, 429 no excesso
- [ ] Teste com dois usuários passando
- [ ] QGIS usa usuário só de leitura
- [ ] Console do Keycloak fechado; MFA para administradores
- [ ] HTTPS e cabeçalhos de segurança
- [ ] Imagens fixadas por digest, sem root quando possível, varridas (Trivy)
- [ ] Actions fixadas por SHA, permissões mínimas
- [ ] Logs sem senha nem token
- [ ] Backup restaurado em teste

Se um segredo vazar: **troque-o**. Apagar o commit não resolve.
