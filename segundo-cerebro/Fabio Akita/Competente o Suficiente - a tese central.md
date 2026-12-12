---
tipo: conceito
tags: [ia, llm, agentes, tese]
autor: "[[Fabio Akita]]"
fonte: https://akitaonrails.com/2026/10/12/llms-agentes-competente-o-suficiente/
data_fonte: 2026-10-12
---
# Competente o Suficiente: a tese central

Síntese do ano de 2026 (virou o capítulo 20 do [[Competente o Suficiente (livro)]]).

## A tese
1. **Os LLMs convergiram.** A arquitetura transformer está perto do teto. Nos benchmarks dele, não há melhora relevante em programação geral desde o Opus 4.5. Os modelos de ponta, incluindo os chineses (Kimi, GLM, DeepSeek), estão no mesmo patamar. **A escolha do modelo virou quase indiferente.**
2. **O salto de 2025-2026 veio do harness agêntico**, não de uma inteligência maior: tool calling, prompt caching, sessões longas, MCP.
3. **Isso já basta.** Modelo + agente + disciplina de engenharia é "competente o suficiente" para automatizar engenharia de software de verdade.

## Linha do tempo dele
| Ano | O que mudou |
|---|---|
| 2019 | GPT-2 mostra que LLM é útil |
| 2020 | GPT-3 começa a guerra dos parâmetros |
| 2022 | Chinchilla: dados de treino pesam tanto quanto parâmetros |
| 2023 | GPT-4 para de divulgar o tamanho; a guerra dos parâmetros acaba |
| 2024 | o1: o último grande salto de "inteligência de base" (raciocínio) |
| 2025 | Otimização: mistura de especialistas, prompt caching, contexto de 1M |
| 2026 | Era agêntica: Claude Code, Codex, MCP |

## Por que o agente compensa um modelo "menos inteligente"
- **Busca sob demanda:** o conhecimento sai dos pesos e vira consulta (web search, fetch, ler arquivos).
- **Tentativa e erro controlada:** propõe, implementa, testa, recebe feedback e corrige.
- Os dois atacam a alucinação na raiz. Mas o loop **precisa de um oráculo**: sem documentação para buscar nem teste para validar, ele gira no vazio.

## Consequências práticas
- O que ainda faz diferença é o **nível de esforço**: baixo para tradução e resumo, alto para bugs difíceis, segurança e otimização.
- **Nem todo problema precisa de LLM gigante.** Muita coisa é classificação disfarçada (rotular, rotear, aplicar regra). Um classificador pequeno resolve mais barato, mais rápido e sem alucinação de formato. "Competência não vem de densidade, vem de encaixe."
- **Não existe mágica para amador.** Pedir código sem saber o que está fazendo devolve *slop*.
- Desconfie do marketing de "AGI chegou" ou "IA poderosa demais": o medo também é produto.

Relacionado: [[Limites dos LLMs segundo Akita]], [[Anti Vibe Coding]]
