---
tipo: aplicacao
tags: [projeto, instagram, checklist]
projeto: agente-autom-instagram
---
# Akita aplicado ao agente Instagram

Checklist com as ideias de [[Fabio Akita]] para o nosso projeto:

## Processo ([[Anti Vibe Coding]])
- [ ] Criar o **CLAUDE.md** com objetivo, arquitetura, stack, variáveis de ambiente, comandos, "obstáculos comuns" e um checklist pós-implementação. Atualizar a cada problema descoberto.
- [ ] **Testes primeiro** em cada funcionalidade. Todo bug vira um teste.
- [ ] Configurar **CI** com lint, testes e scanner de segurança a cada push.
- [ ] Commits pequenos, cada um passando no CI.
- [ ] Pedir **refatoração explicitamente** depois de cada feature grande.
- [ ] Rodar uma **auditoria de segurança** antes de cada release (secrets, permissões, validação).
- [ ] Ter um **deploy automatizado** (`bin/deploy` ou GitHub Actions).

## Decisões ([[Como pedir para um agente]])
- [ ] Usar as 4 partes em cada pedido: o que quero, como, o que não quero, como verificar.
- [ ] Antes de escolher uma biblioteca ou API de Instagram, fazer protótipos em `experiments/` e documentar a escolha em `docs/`.
- [ ] Não montar orquestração multi-agente. Um agente bom, com testes, basta ([[Contra a taxonomia da moda]]).

## Arquitetura ([[Competente o Suficiente - a tese central]])
- [ ] Usar classificador ou regra simples em vez de LLM grande onde for só "rotular e rotear" (ex.: classificar comentários e DMs).
- [ ] **Não deixar o LLM inventar números.** Métricas vêm da API, e o LLM só comenta.
- [ ] Personalidade do perfil: ser explícito no prompt, porque "o LLM suaviza opiniões se você não for explícito".

## Segurança ([[Setup e ferramentas do Akita]])
- [ ] `.env` no `.gitignore` e segredos fora do repositório. Conferir `git diff --cached` antes do push.
- [ ] Rodar o agente em sandbox quando ele tiver permissões amplas.

## Negócio ([[IA, carreira e negócios segundo Akita]])
- [ ] Definir o **dado exclusivo** que o projeto acumula (histórico de engajamento, nicho, horários, respostas), porque esse é o fosso.
- [ ] Respeitar as regras e os limites do Instagram: automação agressiva leva a bloqueio.
