---
tipo: opiniao
tags: [ia, hype, agentes, metodologia]
autor: "[[Fabio Akita]]"
fonte: https://akitaonrails.com/2026/08/18/hot-take-harness-loop-engineering-graph-engineering-sao-bullshit/
data_fonte: 2026-08-18
---
# Contra a taxonomia da moda

> "Quando a tecnologia vira commodity, o dinheiro migra pra taxonomia." Criam nomes novos, depois curso, depois certificação que expira em seis meses.

## Harness engineering
- Para **modelo fraco**, o harness ajuda muito. Para **modelo de ponta**, é ruído (diferença de cerca de 1 ponto no benchmark dele).
- Onde o harness pesa de verdade é **no custo**: o CLI oficial aproveita o cache nativo e pode sair mais de 5x mais barato.
- "Harness bom é o que cobra menos e não atrapalha."

## Orquestração pesada / multi-agente
- **A conta:** 10 etapas com 90% de acerto cada dão cerca de 35% de acerto no total.
- No benchmark dele, o mesmo modelo caiu de 91 para 24 pontos debaixo de um orquestrador.
- Nenhuma combinação "modelo forte orquestrando modelo barato" bateu um modelo de ponta sozinho num harness maduro.
- A Cognition ("Don't Build Multi-Agents") e a própria Anthropic dizem coisas parecidas: multi-agente gasta muito mais tokens e programação é um domínio ruim para isso.
- **Onde faz sentido:** trabalho realmente paralelo e independente (map-reduce).

## Spec-Driven Development
- "Uma spec precisa o bastante pra gerar código correto já é um programa — só que em prosa. E prosa não compila."
- A spec vira mentira no primeiro hotfix. É o MDA/UML de 20 anos atrás com um LLM pendurado.
- Agora que iterar ficou barato, o SDD propõe aumentar a fase de planejamento: "direção errada, na hora errada".
- **Onde faz sentido:** time grande, código legado, trabalho assíncrono entre fusos (o bom e velho documento de design).

## Como se defender
Pergunte: "Onde estão os seus projetos que ficaram melhores por causa dessas técnicas?" Os termos existem para gerar FOMO, e FOMO é o modelo de negócio.

Relacionado: [[Anti Vibe Coding]], [[Competente o Suficiente - a tese central]]
