# Convenção de descrição de PR

Vale para todos os repositórios. A convenção tem três partes, e num projeto comum nenhuma delas é copiada.

- **Template de PR**: fica uma vez só no repositório público [`krasinski29/.github`](https://github.com/krasinski29/.github) (cópia local em `~/dev/.github`). O GitHub o usa em todo repositório da conta que não tenha template próprio. Não copie para os projetos.
- **Regras de escrita**: ficam na skill global `pr-description`, em `skills/`. Não copie.
- **Seção do `AGENTS.md`**: `agents-section.md`, nesta pasta. Copie só para repositórios onde trabalham outros agentes ou outras pessoas, junto com o template (veja abaixo).

## Num projeto que precisa da seção

1. Acrescente o conteúdo de `agents-section.md` ao `AGENTS.md` do projeto (crie o arquivo se não existir).
2. Copie também o `pull_request_template.md` de `krasinski29/.github` para o `.github/pull_request_template.md` do projeto. A seção manda preencher esse arquivo, e o template padrão da conta não vem no clone: sem a cópia, o agente não o encontra.
3. Se o projeto tiver `CLAUDE.md`, acrescente a mesma seção nele ou uma linha apontando para o `AGENTS.md`.
4. Se o projeto já tiver convenção própria de PR (uma skill como `open-pr`, ou regras no `CLAUDE.md`), esta convenção vale: ajuste a do projeto para delegar título e descrição à skill `pr-description`. Uma skill que abre o PR com `gh pr create --body` ignora o template.

## Repositório fora da conta krasinski29

O template padrão não vale lá. Copie o `pull_request_template.md` de `krasinski29/.github` para o `.github/pull_request_template.md` do repositório.

## Manter em sincronia

A seção do `AGENTS.md` repete as regras da skill de propósito: serve a agentes que não leem skills. Ao mudar uma, mude a outra.
