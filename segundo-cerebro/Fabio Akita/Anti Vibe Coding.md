---
tipo: conceito
tags: [ia, metodo, xp, tdd, claude-code]
autor: "[[Fabio Akita]]"
fonte: https://akitaonrails.com/2026/02/20/do-zero-a-pos-producao-em-1-semana-como-usar-ia-em-projetos-de-verdade-bastidores-do-the-m-akita-chronicles/
---
# Anti Vibe Coding: o método do Akita

Ele chama de **Agile Vibe Coding**: XP (Extreme Programming) com LLM, ou seja, testes, Clean Code, CI, pair programming e deploy.

> "IA programando sozinha é a receita pro desastre." O agente é um **par de pair programming**, não um gerador de código.

> "A ideia é 10% do trabalho; os outros 90% são engenharia de software, a de sempre."

## Divisão de papéis
- **O humano decide o quê e o porquê.** O agente decide o **como**. Inverter piora o resultado.
- Você **navega** (direção, contexto, freio) e o agente **pilota** (escreve, roda testes, propõe).
- "O agente nunca diz 'não'. Isso é um bug, não uma feature. Você é o freio. Você é o code review. Você é o adulto na sala."

## As 8 lições (M.Akita Chronicles: 274 commits, 8 dias, 1.323 testes)
1. Vibe coding sem disciplina é protótipo descartável.
2. **TDD é mais importante com IA, não menos.** O CI pegou mais de 50 bugs reais.
3. O humano decide o quê; o agente decide o como.
4. **Refatoração contínua é obrigatória.** O agente empilha código.
5. Documentação no **CLAUDE.md** dá retorno imediato (o dele tinha 702 linhas).
6. **Small releases:** cada commit passa no CI e pode ir para produção.
7. Segurança é hábito, não fase (scanner de segurança em todo commit).
8. O agente nunca diz não. Você é o freio.

## O contra-exemplo: FrankMD
Mesmo dev e mesmo agente, mas sem disciplina: um arquivo chegou a 5.000 linhas, exigiu 6 refatorações de emergência e testes retroativos. Resultado: **11 commits/dia, contra 34 commits/dia** do projeto com XP. "A variável não foi a IA — foi o processo."

## Onde a IA vai bem e onde vai mal
| Faz bem | Faz mal |
|---|---|
| Boilerplate e scaffolding | Decisões de arquitetura (tende a over-engineering) |
| Testes e edge cases | Conhecimento de domínio específico |
| Refatoração mecânica | Opiniões (suaviza tudo) |
| Pesquisa contextual | Segurança proativa (não sugere o que você não pediu) |
| Consistência com os padrões do projeto | Priorização (faz tudo com igual entusiasmo) |

## Hábitos de prompt para refatorar (do post do toolkit)
- **No início:** "Use as melhores práticas. Evite duplicação. Adicione unit tests para toda feature nova. Não crie abstração antes de precisar."
- **Depois de uma feature grande:** "Reavalie com calma. Delete código morto. Refatore duplicações. Adicione testes faltantes. Não mude comportamento sem teste."
- **Antes do release:** "Faça uma auditoria: vazamento de secrets, permissões perigosas, comandos destrutivos, path traversal, falta de validação." Rode com dois modelos, porque cada um acha coisas diferentes.

## Software emerge, não se planeja
As features mais importantes nasceram de problemas que apareceram no caminho (job falhando em silêncio, site bloqueando o scraper, e-mail preso num limbo). "Nenhum spec do mundo prevê isso."

Relacionado: [[Como pedir para um agente]], [[Setup e ferramentas do Akita]], [[Contra a taxonomia da moda]]
