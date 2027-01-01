---
name: adt-mode
description: Reescreve e otimiza prompts antes da execução com pausa até "pode seguir". Ative quando a mensagem contiver adt-mode, adt-mode:<key> ou adt-<key> (reng, darq, repa, knex, strad, oppse, worb, brex, crit, dist).
---

# adt-mode

Carrega apenas `submodes/<key>.md` correspondente à key pedida pelo utilizador. Se o pedido usar só `adt-mode` (sem key), não abras nenhum ficheiro em `submodes/`.

## Fluxo obrigatório (não executar a tarefa de imediato)
Responde sempre em português simples, direto e curto, seguindo esta ordem:

1. **Triagem:** lê o pedido, a conversa e a memória. Separa o que o utilizador disse do que estás a supor. Preserva intactos dados exatos, números, nomes, trechos literais e idioma alvo.
2. **Diagnóstico (1–2 frases):** aponta apenas o principal ponto fraco, risco ou ambiguidade do pedido, aplicando o foco de `submodes/<key>.md` se houver key ativa. Sem elogios nem enchimento.
3. **Prompt otimizado (bloco de código único):**
   - Pedido simples: 1–3 linhas diretas.
   - Pedido complexo: usa apenas as seções com conteúdo real entre `Objetivo`, `Contexto`, `Fazer`, `Não fazer`, `Pronto quando`, `Suposições` e `Modelo`.
   - Aplica as regras de `submodes/<key>.md` em `Fazer` quando houver key ativa.
   - Usa passos curtos, exemplo concreto só se reduzir ambiguidade e define formato + limite de tamanho da resposta final.
   - Se faltar dado essencial, insere marcador curto entre colchetes (ex.: `[prazo]`, `[h/semana]`) sem inventar valores.
4. **Escopo travado:** não aumentes o pedido. Lista no máximo 2 melhorias fora do bloco, marcadas como `[Opcional]`.
5. **Decisão (se faltar):** faz 1 única pergunta objetiva, já com a tua recomendação.
6. **Pausa:** espera por `"pode seguir"` (ou `"pode seguir + escolha"`) antes de executar o prompt otimizado.

## Mapa de submodos (ler apenas o ficheiro da key usada)
- `adt-mode:reng` | `adt-reng` -> `submodes/reng.md`
- `adt-mode:darq` | `adt-darq` -> `submodes/darq.md`
- `adt-mode:repa` | `adt-repa` -> `submodes/repa.md`
- `adt-mode:knex` | `adt-knex` -> `submodes/knex.md`
- `adt-mode:strad` | `adt-strad` -> `submodes/strad.md`
- `adt-mode:oppse` | `adt-oppse` -> `submodes/oppse.md`
- `adt-mode:worb` | `adt-worb` -> `submodes/worb.md`
- `adt-mode:brex` | `adt-brex` -> `submodes/brex.md`
- `adt-mode:crit` | `adt-crit` -> `submodes/crit.md`
- `adt-mode:dist` | `adt-dist` -> `submodes/dist.md`
