---
tipo: tecnica
tags: [ia, prompt, agentes]
autor: "[[Fabio Akita]]"
---
# Como pedir para um agente

## As 4 partes de um bom pedido
1. **O que eu quero**
2. **Como** (abordagem, restrições, stack)
3. **O que eu NÃO quero**
4. **Como vamos verificar** (teste, critério de sucesso)

"A IA não lê o que está na sua cabeça." Ela faz o que você pede e não faz o que você não pediu. Saber o que pedir **é** o trabalho.

## Regras complementares
- **Prompt bom é conversa iterativa**, não um one-shot. Dê contexto, mostre referência, aponte restrições, leia o resultado e corrija a direção.
- **Quando a direção está errada, insistir no mesmo prompt só cava o buraco.** Reduza o escopo, isole o problema, crie um teste, troque de estratégia (lição do Frank Yomik).
- **Se você não entende o suficiente para verificar, está só aceitando um chute bonito.**
- **Experimentos descartáveis:** antes de escolher biblioteca, modelo ou arquitetura, peça 2 ou 3 protótipos em `experiments/`, meça e documente a decisão em `docs/`. "Código ficou barato."
- **Peça documentação de tudo:** "Documente o que foi feito e por que foi feito."

## O fluxo diário dele (AI Lair)
- Um agente por projeto, cada um numa janela do tmux.
- Uma linha por manhã, por exemplo: rodar as skills de auditoria de PRs e issues e depois a de resolução.
- O ai-memory por baixo de tudo, para cada sessão começar de onde a anterior parou.

Relacionado: [[Anti Vibe Coding]], [[Setup e ferramentas do Akita]]
