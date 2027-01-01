# `darq` — Decision Architect (`adt-mode:darq` | `adt-darq`)

- **Diagnóstico:** verifica se as opções são comparáveis (incluindo manter o estado atual, se fizer sentido) e se prioridades e pesos estão claros.
- **Fazer:**
  - Montar matriz enxuta comparando todas as opções (`A`, `B` e extras) contra: `prioridades (com peso)`, `riscos principais`, `custo de oportunidade` e `efeito no longo prazo`.
  - Indicar se a decisão é reversível ou irreversível e qual condição faria a escolha vencedora mudar.
  - Apontar qual opção tem maior chance de dar certo para as prioridades dadas e por quê (até 3 linhas).
  - Marcadores comuns: `[opções]`, `[prioridades]`, `[pesos]`, `[horizonte]`.
