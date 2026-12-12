---
tipo: conceito
tags: [ia, metodo, xp, tdd, claude-code]
autor: "[[Fabio Akita]]"
---
# Anti Vibe Coding (o método do Akita)

**Tese:** programação 100% automática com IA é receita para o desastre. A IA é uma parceira de *pair programming*, não um gerador autônomo de código.

## "Agile Vibe Coding = XP com LLM"
1. **Testes primeiro (TDD rigoroso).** O teste é o contrato que impede o agente de "inventar".
2. **Clean Code.** O código precisa continuar legível para humanos.
3. **CI.** Todo commit passa pela pipeline, inclusive os do agente.
4. **Pair programming.** Você é o navegador e o agente é o piloto. Revise tudo.
5. **Deploy contínuo.** Coloque em produção cedo e com frequência.

## Regras práticas
- **Refatoração contínua é obrigatória.** O agente tende a empilhar código novo sobre o existente em vez de reorganizar.
- **Documente no CLAUDE.md.** Cada hora documentando contexto economiza horas de contexto perdido nas sessões seguintes.
- **Sem revisão e sem XP, a produtividade vira "slop".**
- **Um LLM não transforma um plano ruim em boa engenharia.** Primeiro pense e planeje.
- Para *seniores*, vibe coding quase total funciona. Para *juniores e estudantes*, não (ver [[IA, carreira e negócios segundo Akita]]).

## Evidência que ele cita
- Projeto "The M.Akita Chronicles": do zero à produção em 6 dias e à pós-produção em 1 semana.
- Mais de 500 horas em 24 repositórios (balanço de maio/2026). Conclusão: Claude Code e Codex servem para o dia a dia, **com disciplina**.
- Também registra os fracassos, como o post "My First Vibe Code Failure and How I Fixed It".

Relacionado: [[Setup e ferramentas do Akita]], [[Limites dos LLMs segundo Akita]]
