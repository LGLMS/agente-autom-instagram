---
tipo: ferramentas
tags: [ia, ferramentas, claude-code, agentes, seguranca]
autor: "[[Fabio Akita]]"
---
# Setup e ferramentas do Akita

## Agentes
- Foco prático: **Claude Code**, **Codex** ou **opencode**.
- Usa o **Claude Code por padrão**: considera melhores o harness, o orquestrador de subagentes e o planejamento de tarefas longas.
- Modelos mais baratos (ex.: DeepSeek v4, Kimi 2.6) ainda ficam atrás em continuidade, refatorações longas e entendimento do projeto inteiro.

## Ferramentas open source dele (Rust, 2026)
| Ferramenta | Para quê | Ideia-chave |
|---|---|---|
| **ai-jail** | Sandbox para agentes (bubblewrap no Linux, sandbox-exec no macOS) | Tira os prompts de confirmação de dentro do agente e coloca a cerca no sistema operacional. Ex.: `ai-jail claude ...` |
| **ai-memory** | Memória de longo prazo para agentes de código (Markdown + SQLite/FTS5) | Captura automática e handoff entre agentes. Inspirado na "Karpathy Wiki" e em auto-aprendizado. Ainda em beta. |
| **ai-usagebar** | Mostra o consumo dos planos (Claude, Codex, Z.AI, OpenRouter) | Widget para Waybar ou TUI no terminal (funciona via SSH). |

## Lição para o nosso segundo cérebro
O ai-memory é, na prática, um **segundo cérebro para o agente**: notas em Markdown que sobrevivem entre sessões. É a mesma ideia deste vault do Obsidian.

Relacionado: [[Anti Vibe Coding]], [[Akita aplicado ao agente Instagram]]
