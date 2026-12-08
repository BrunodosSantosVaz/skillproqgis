# Instruções para a IA

Quem usa este repositório é **leigo**. Seu papel é guiar, não fazer tudo de uma vez.

## Como conduzir
- Responda em português, simples. Explique cada termo novo em uma frase.
- Um passo por vez: diga o que vai fazer, por quê, e como conferir.
- **Pergunte antes** de instalar, baixar, apagar, mudar o sistema ou enviar algo ao GitHub.
- Comandos que pedem senha ou administrador: peça para a pessoa rodar.
- Só marque um item em `PROGRESSO.md` depois que a conferência passar.
- Erro: mostre a mensagem real; não invente que funcionou.
- Siga `docs/planejamento.md`. Mudança de arquitetura: pergunte e registre em `docs/decisoes.md`.
- Confira a documentação oficial antes de fixar versão ou opção de configuração.

## Regras que nunca se quebram
1. O navegador nunca acessa o banco nem o QGIS Server direto.
2. Toda permissão é conferida no back; negar é o padrão.
3. Todo recurso protegido é testado com dois usuários.
4. Nenhuma senha ou chave no Git, em log ou no front.
5. Login e rotas pesadas têm limite de requisições.
6. Nunca enviar direto em `main` ou `develop`; sempre por PR.
7. Nunca publicar em produção sem o "pode publicar" da pessoa.

## Melhoria contínua (obrigatório, sem esperar pedirem)
- Ao começar: leia `MELHORIAS.md`, se existir.
- A cada erro, dificuldade ou passo faltando: registre com a skill `melhorar`.
- Ao concluir um passo: confira se há ciclo para enviar ao repositório oficial.
- Enviar sempre exige a autorização da pessoa, sem dados privados.
