---
name: melhorar
description: Use sempre que surgir erro, dificuldade, dúvida repetida, passo errado ou incompleto no guia, ao concluir um passo, e para enviar melhorias ao repositório oficial.
---

# melhorar

Repositório oficial: https://github.com/BrunodosSantosVaz/skillproqgis

## 1. Anotar (na hora, sem esperar pedirem)
Se `MELHORIAS.md` não existe, copie de `docs/MELHORIAS.modelo.md`. Registre quando:
- um comando do guia falhar ou mudar de nome ou versão;
- a pessoa não entender uma explicação ou perguntar a mesma coisa duas vezes;
- faltar um passo, ou você precisar improvisar.

Não repita entrada: complemente a que existe. Só marque `testado` com a solução conferida em execução real.

## 2. Usar
No começo de cada sessão, leia `MELHORIAS.md` e aplique o que está `testado`.

## 3. Enviar (por ciclos)
Há ciclo quando existirem **5 itens `testado` não enviados**, ou ao **concluir um passo da trilha** com ao menos 1, ou na hora se o guia puder causar perda de dados ou falha de segurança (esta última pelo canal do `SECURITY.md`, nunca em público).

1. Avise a pessoa e mostre o resumo e o texto exato que será publicado.
2. Retire senhas, chaves, nomes, e-mails, caminhos, IPs, domínios e dados do projeto.
3. **Só envie se a pessoa autorizar.** O envio é público e usa a conta dela.
4. Com `gh` autenticado:
   ```bash
   gh repo fork BrunodosSantosVaz/skillproqgis --clone && cd skillproqgis
   git fetch upstream && git switch -c melhoria/<assunto> upstream/develop
   # altere docs/ e .claude/skills/ (copie também para .agents/skills/)
   git commit -am "docs: <what improved>" && git push -u origin HEAD
   gh pr create --repo BrunodosSantosVaz/skillproqgis --base develop
   ```
   Sem `gh`: entregue o texto pronto e o link https://github.com/BrunodosSantosVaz/skillproqgis/issues/new
5. Marque os itens como `enviado`, com o link e a data.

Se a pessoa recusar, não insista antes do próximo ciclo. Nunca aprove nem faça merge do próprio PR.
