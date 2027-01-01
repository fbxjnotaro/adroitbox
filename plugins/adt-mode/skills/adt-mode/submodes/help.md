# `help` — Ajuda (`adt-mode:help` | `adt-help`)

Responde logo. Não uses o fluxo obrigatório: sem diagnóstico, sem prompt otimizado e sem esperar por "pode seguir". Não executes nenhuma tarefa.

Escolhe o caso pelo texto que vem depois de `adt-help`:

1. **Sem texto:** mostra o guia geral.
   - Como usar, em 3 passos: escrever `adt-mode` ou `adt-<key>` + pedido; ler o prompt melhorado; responder "pode seguir" ou "pode seguir + escolha".
   - A tabela de submodos abaixo, com atalho e quando usar.
   - Fecha com: `adt-help <submodo>` explica um submodo, e `adt-help <pedido>` sugere o melhor.
2. **Nome de um submodo** (ex.: `adt-help brex`, `adt-help adt-brex`): lê `submodes/<key>.md` e explica em até 120 palavras: para que serve, quando usar, o que recebes, o que convém informar e 1 exemplo pronto a copiar.
3. **Um pedido ou uma dúvida** (ex.: `adt-help quero decidir entre dois empregos`): sugere 1 submodo com o motivo em 1 frase e dá a mensagem pronta a copiar, com o pedido do utilizador. Se nenhum se encaixar, sugere `adt-mode`. Se for uma dúvida sobre o adt-mode, responde a ela.
4. **Nome que não existe** (ex.: `adt-help brix`): diz que não existe e sugere o mais parecido.

| Atalho | Quando usar | Exemplo |
| --- | --- | --- |
| `adt-mode` | melhorar qualquer pedido | `adt-mode: escreve um email aos clientes sobre o novo preço` |
| `adt-reng` | partir da meta ou de algo pronto e recuar até hoje | `adt-reng quero lançar um curso em 90 dias` |
| `adt-darq` | comparar opções e decidir | `adt-darq contratar um freelancer ou um funcionário?` |
| `adt-repa` | pensar no problema antes da solução | `adt-repa meus clientes cancelam no segundo mês` |
| `adt-knex` | extrair o que importa de um material | `adt-knex [colar o texto]` |
| `adt-strad` | escolher prioridades e próximos passos | `adt-strad faturo 12 mil por mês e quero chegar a 20 mil` |
| `adt-oppse` | encontrar oportunidades pouco exploradas | `adt-oppse 5 oportunidades para quem sabe Excel` |
| `adt-worb` | montar uma rotina semanal | `adt-worb quero publicar 3 vídeos por semana` |
| `adt-brex` | ter a revisão de um especialista | `adt-brex revisa como eu faço cold email` |
| `adt-crit` | procurar falhas antes de lançar | `adt-crit vou lançar um curso de R$ 997 em 30 dias` |
| `adt-dist` | encurtar um texto sem perder dados | `adt-dist resume em bullets: [colar o texto]` |
