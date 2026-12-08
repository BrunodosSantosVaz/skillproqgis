# 9. Produção (futuro)

## Antes
- [ ] Servidor, domínio e responsável definidos
- [ ] Certificado público (Caddy automático) no lugar do local
- [ ] Segredos novos, diferentes dos de desenvolvimento
- [ ] Backup automático, guardado fora do servidor, com restauração testada
- [ ] Monitoramento e alerta
- [ ] [Segurança](seguranca.md) conferida
- [ ] LGPD avaliada, se houver dado pessoal

## Publicar
PR de `develop` para `main`. O merge publica **as mesmas imagens** já testadas (pelo digest), sem reconstruir.
O servidor de produção tem runner próprio, com outro rótulo e outros segredos.

## Voltar versão
Reimplantar o digest anterior. Migrações não são desfeitas; restaurar backup só em caso de perda de dados, sabendo que se perde o que veio depois.
