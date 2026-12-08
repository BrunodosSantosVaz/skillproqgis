# 7. Front e back (Next.js)

## Criar
`npx create-next-app@latest apps/web` (TypeScript, App Router). Mapa com MapLibre; login com Auth.js e o provedor Keycloak.

## As peças, nesta ordem
1. Rota de saúde `/api/health`.
2. Login e logout (cookie `HttpOnly`; nada de token no `localStorage`).
3. **Rota do mapa** `/api/mapa/<nome>`: a parte mais importante.
4. Tela com o mapa, lista de camadas e clique para ver atributos.

## Regras da rota do mapa
- Sem login → 401. Sem permissão → 403. Excesso → 429.
- Só as operações usadas (`GetMap`, `GetFeatureInfo`) e só parâmetros de uma lista.
- Recusar parâmetro repetido, `MAP` e `FILTER` vindos do navegador.
- Conferir `LAYERS` **e** `QUERY_LAYERS` com o `acesso.json`.
- Limitar tamanho da imagem e quantidade de resultados.
- Dados do banco aparecem na tela como texto, nunca como HTML.

## Testes obrigatórios
Usuário leitor pedindo camada de admin recebe 403 (inclusive pelo clique de atributos).

## Pacote
`Dockerfile` em etapas, usuário não-root, imagem base fixada por digest.
