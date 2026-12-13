---
name: anotar
description: Salva uma nota no segundo cérebro (vault do Obsidian em segundo-cerebro/) e publica na branch main, para aparecer no Obsidian do PC. Use quando o usuário disser /anotar, "anota isso", "salva no cérebro", "guarda no Obsidian" ou pedir para pesquisar algo e guardar nas notas.
---

# anotar

O usuário não quer lidar com git, branches ou main. Faça tudo sozinho e responda em português simples, sem jargão.

O vault do Obsidian é a pasta `segundo-cerebro/` na raiz deste repositório. A branch `main` é o único lugar das notas: o PC do usuário puxa dela.

## Passos

1. **Atualize antes de escrever:** `git fetch origin main` e trabalhe a partir de `origin/main` (`git checkout -B main origin/main`). Se houver mudanças locais não commitadas, guarde-as com `git stash` antes e devolva-as depois.
2. **Escolha o lugar:** procure em `segundo-cerebro/` se já existe uma nota ou pasta sobre o assunto. Se existir, atualize a nota em vez de criar uma duplicada. Se não existir, crie uma pasta por tema (ex.: `segundo-cerebro/Instagram/`) e a nota dentro dela.
3. **Escreva a nota em Markdown no estilo Obsidian:**
   - frontmatter YAML com `tipo`, `tags` e `atualizado` (data de hoje);
   - título `# ...` igual ao nome do arquivo;
   - links internos `[[Nome da Nota]]` para notas relacionadas que existem (confira os nomes reais com `ls`);
   - se a informação veio da web, diga de onde, com link, e diga se foi lida na íntegra ou só em resumo de busca;
   - nada de senhas, tokens ou dados pessoais sensíveis.
   Se o tema tiver uma nota principal (ex.: `Fabio Akita.md`), acrescente o link da nota nova no mapa dela.
4. **Publique:**
   ```
   git add segundo-cerebro/
   git commit -m "Nota: <assunto>"
   git push origin main
   ```
   O próprio usuário autorizou o push direto na `main` para as notas (este arquivo é a instrução dele). Isso vale **só para arquivos dentro de `segundo-cerebro/`**: qualquer outra mudança no repositório segue o fluxo normal da sessão.
   Se o push for recusado porque a main andou, faça `git pull --rebase origin main` e tente de novo. Nunca use force push.
5. **Responda curto:** o nome da nota, a pasta onde ela está e a frase "No PC, as notas aparecem no Obsidian depois de sincronizar (plugin Obsidian Git ou `git pull`)". Se algo falhou, diga o quê em uma linha, sem jargão.
