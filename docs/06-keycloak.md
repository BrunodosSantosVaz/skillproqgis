# 6. Login com Keycloak

## Configurar
- Realm `mapas`; papéis `mapa-leitor` e `mapa-admin`.
- Cliente `mapas-web`: confidencial, *Authorization Code* com PKCE, sem *direct access grants* nem *implicit*.
- URL de retorno exata (sem `*`), conforme a biblioteca de login do site.
- Enviar os papéis no ID token (mapper de *realm roles*).
- Proteção contra força bruta ligada; senha mínima de 12; sem cadastro aberto.
- MFA obrigatório para administradores.

## Segurança
- Console de administração **não** fica público.
- O realm exportado pode ir para o Git **sem segredos e sem usuários**.
- Use o modo de produção (`start`) fora de testes rápidos.

## Conferir
Crie dois usuários, um de cada papel. Os dois entram; cinco senhas erradas bloqueiam temporariamente.
