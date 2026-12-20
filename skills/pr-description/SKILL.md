---
name: pr-description
description: Use ao abrir ou atualizar um pull request, para escrever a descrição seguindo o template do repositório, com evidência real de verificação. Também quando disserem "abre o PR", "cria o pull request", "escreve a descrição do PR", "atualiza a descrição do PR", ou antes de rodar gh pr create ou gh pr edit. Do NOT use for revisar o código de um PR (use code-review), mensagem de commit, release notes ou changelog.
license: CC-BY-4.0
metadata:
  author: krasinski29
  version: '1.0.0'
---

# Descrição de PR

A descrição é o único contexto que o próximo leitor (eu no futuro, outro agente ou um revisor) recebe. Ela registra a intenção, não o diff.

## Passos

1. Leia o template em `.github/pull_request_template.md`. Se não existir, use as seções: Por quê, O que muda, Decisões, Verificação, Atenção.
2. Leia o diff real contra a branch base. Não escreva a partir da memória da sessão.
3. **Por quê**: use o que eu disse (pedido, issue, spec). Se faltar, pergunte. Não invente motivação.
4. **O que muda**: comportamento antes → depois. Não liste arquivos nem detalhes de implementação.
5. **Decisões**: o que foi escolhido, o que foi descartado e por quê. Só inclua o que de fato foi decidido.
6. **Verificação**: rode os comandos de teste/lint/build do projeto e cole o comando com o resultado real. Se algo não foi rodado, diga em "Não testado". Nunca escreva "testado" sem evidência.
7. **Atenção**: compare o diff com o pedido original. Liste qualquer arquivo, dependência, schema ou config alterado fora do pedido e explique. Inclua incertezas e dívida deixada, ou escreva "nada".
8. Título: `<type>: <verbo no imperativo>`, uma linha que se entende sozinha, sem ponto final. O type é o prefixo da branch (`<type>/<descrição>`): `feat/pr-description` → `feat: adicione a skill pr-description`. Types: `feat`, `fix`, `chore`, `docs`, `test`, `ci`, `refactor`.
9. Mantenha a descrição mais curta que a mudança. Se novos commits mudarem a evidência, atualize a descrição.

## Não faça

- Afirmar "retrocompatível", "sem riscos" ou similar sem verificar.
- Preencher seção com texto genérico. Se não se aplica, escreva "nada".

## Exemplos

### Abrir um PR novo

Pedido: "abre o PR dessa branch".
Ações: ler o template; rodar `git diff origin/<base>...HEAD`; tirar o "Por quê" do pedido feito na sessão; rodar os testes do projeto; criar com `gh pr create --title "..." --body-file` apontando para a descrição salva num arquivo temporário.
Resultado: PR com todas as seções do template preenchidas e a saída real dos testes em "Verificação".

### Atualizar depois de novos commits

Pedido: "subi mais dois commits, atualiza o PR".
Ações: reler o diff completo contra a base; rodar de novo o que mudou a evidência; reescrever as seções afetadas; aplicar com `gh pr edit <número> --body-file`.
Resultado: descrição que bate com o diff e a evidência atuais.

## Quando algo falha

- **Teste, lint ou build falhou**: cole a falha real em "Verificação" e avise o usuário. Não escreva que passou.
- **O projeto não tem comando de teste**: diga em "Não testado" o que ficou sem verificação e por quê.
- **Branch base desconhecida**: use `gh pr view --json baseRefName` para um PR que já existe, ou `gh repo view --json defaultBranchRef` para um PR novo.
- **`gh` ausente ou sem autenticação**: entregue título e descrição prontos para colar e diga que o PR não foi aberto nem atualizado.
- **A branch não tem prefixo de type**: escolha o type pelo diff e diga ao usuário qual escolheu.
- **O projeto tem outra convenção de PR** (uma skill própria como `open-pr`, ou regras no `CLAUDE.md`/`AGENTS.md`) que diverge desta: esta vale em todos os repositórios. Siga esta e avise o usuário do conflito, para alinhar a do projeto.
