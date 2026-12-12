---
tipo: conceito
tags: [ia, llm, fundamentos, hype]
autor: "[[Fabio Akita]]"
---
# Limites dos LLMs segundo Akita

## Bons em reproduzir, caros no que não existe
- Os modelos aprenderam com código **público**. Mas 81,5% da atividade no GitHub é privada e não treinou nenhum modelo.
- Onde existe algo parecido publicado, a IA replica rápido. Onde não existe, ela gira em loops longos e caros, e alguém precisa assumir: definir o que é "certo", criar o oráculo, escrever os testes.
- O modelo servido é um **arquivo estático**: não aprende nada com a sua sessão.
- Linguagem nova demais (ex.: Bend 2) não tem corpus, e o loop gira no vazio.

## O que ele não é
- Não "pensa" como um humano. Sozinho, é um "papagaio caro".
- A AGI não está chegando com a arquitetura atual. Não há definição consensual nem teste real, e os modelos pararam de ficar muito mais inteligentes. **"As ferramentas são excelentes mesmo assim."**
- Não vai evoluir para sempre: estamos no teto da curva S.

## O que funciona contra a alucinação
- Buscar fontes (fetch, documentação) e testar (o loop com teste pega a invenção).
- **Dar testes ao modelo muda o resultado.** No benchmark com 7 linguagens e 4 modelos, nenhuma linguagem ganhou, e os testes fizeram mais diferença que tudo.
- No projeto da newsletter, o LLM **inventava números de mercado**. A solução foi usar dados reais de uma API mais o comentário do LLM.

## Segurança do código gerado
Num teste de 2025 com mais de 100 modelos, 45% das amostras de código falharam em testes de segurança. Tudo o que vai para produção precisa de revisão de alguém experiente.

Relacionado: [[Competente o Suficiente - a tese central]]
