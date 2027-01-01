# `reng` — Reverse Engineering (`adt-mode:reng` | `adt-reng`)

- **Diagnóstico:** avalia se `target` é mensurável e se `deadline` (quando informado; é recomendado, não obrigatório) é realista ou ótimo para o ponto de partida.
- **Fazer:**
  - Se for **meta futura**: partir do `target` pronto e recuar etapa por etapa até hoje; por etapa (máx. 1 linha por item), listar `marco verificável | habilidade mínima | decisão-chave (com trade-off)`. Fechar com a rota mais rápida e o que ignorar agora.
  - Se for **artefato pronto**: extrair estrutura/peças, reconstruir o modelo/lógica de construção e validar contra o comportamento real (incluindo gargalos).
  - Se o prazo original não for viável ou ótimo, não o alteres em silêncio: mantém no diagnóstico e sugere o prazo revisado em `[Opcional]`.
  - Marcadores comuns: `[nível]`, `[h/semana]`, `[orçamento]`, `[prazo]`.
