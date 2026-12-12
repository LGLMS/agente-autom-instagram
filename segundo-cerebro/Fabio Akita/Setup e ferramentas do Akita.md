---
tipo: ferramentas
tags: [ia, ferramentas, claude-code, agentes, seguranca]
autor: "[[Fabio Akita]]"
fonte: https://akitaonrails.com/2026/05/24/dicas-e-toolkit-de-ia-do-akita-ai-jail-ai-memory-ai-usagebar/
---
# Setup e ferramentas do Akita

## Primeiro: pare de colecionar agente
- Foque em **Claude Code, Codex ou opencode**. Só isso.
- O melhor custo-benefício para programação pesada (maio/2026): os modelos de ponta da Anthropic e da OpenAI nos **planos mensais subsidiados**. Pagar por token é caro.
- Ele alterna entre Claude Code e Codex por causa dos **limites dos planos**, não por "arquitetura multi-agente".
- DeepSeek, Kimi e modelos locais são úteis, mas ainda não substituem o fluxo principal.
- Rodar vários LLMs em paralelo (planner + executor + revisor + juiz) não compensa: aumenta custo, latência e erros.
- "O segredo não é ter um monte de agentes. O segredo é processo de engenharia."

## As ferramentas dele (open source, em Rust)
| Ferramenta | O que faz | Como ele usa |
|---|---|---|
| **ai-jail** | Sandbox para agentes (bubblewrap + Landlock no Linux, sandbox-exec no macOS) | Combina com o modo sem confirmação do agente: tira a fricção dentro do agente e põe uma cerca no sistema operacional. Só a pasta do projeto fica com escrita. Tem `--mask .env` e `--private-home`. **Não é segurança absoluta**: para código hostil, use uma VM. |
| **ai-memory** | Memória de longo prazo entre sessões e entre agentes (Markdown + SQLite/FTS5, exposto via MCP) | Captura prompts e tool calls por hooks e consolida em páginas Markdown. Faz handoff entre Claude, Codex e opencode. É para contexto **transitório**; o que precisa durar vai para `docs/`. |
| **ai-usagebar** | Mostra o consumo e o reset dos planos de vários provedores | Ele bate o olho e decide se troca de agente antes de estourar o limite no meio de uma refatoração. |
| **ghpending** | Lista os PRs e issues pendentes de todos os repositórios | Depois pede ao agente: "revisa os PRs, roda os testes, mergeia" ou "avalia as issues e responde". |
| **llm-coding-benchmark** | O benchmark próprio dele | "Traga dado acionável ou fique quieto." |

## Segurança e backup
- O risco mais comum não é o agente apagar tudo: **é você vazar segredo no Git**. Olhe `git status` e `git diff --cached` antes do push.
- Segredos ficam fora do projeto, num gerenciador de senhas.
- Tenha camadas: Git remoto com push frequente, snapshots, backup externo. "Ferramenta nenhuma substitui backup."
- Os casos de "o agente apagou meu home" geralmente são usuário aprovando sem ler ("modo zumbi").

## Deploy automatizado
"Se depender de ritual manual, você vai parar de fazer." Quase todo projeto dele tem um `bin/deploy`, e o agente cuida de Docker, CI e releases.

## Ligação com o nosso segundo cérebro
O ai-memory é, na prática, um segundo cérebro para o agente: "a spec tenta adivinhar o projeto; a wiki registra o projeto". É a mesma ideia deste vault do Obsidian.

Relacionado: [[Anti Vibe Coding]], [[Contra a taxonomia da moda]], [[Akita aplicado ao agente Instagram]]
