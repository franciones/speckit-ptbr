# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O que é

Sobreposição pt-BR do [GitHub Spec Kit](https://github.com/github/spec-kit), não um fork: 16 arquivos traduzidos (templates, constituição e skills do Claude Code) copiados por cima de um projeto gerado pela CLI oficial `specify`. Documentação, mensagens dos scripts e commits deste repositório são em português.

`ptbr/CLAUDE.md` é um **produto** do pacote (vai para os projetos dos usuários e entra no prompt de tradução), não a orientação deste repositório. Não confundir com este arquivo.

## Comandos

```powershell
.\scripts\validate.ps1                    # único teste do repositório; o CI roda o mesmo script. Sai com 1 se falhar
.\scripts\sync-upstream.ps1 -CheckOnly    # só verifica o upstream (sai com 2 se mudou), mas reinstala a CLI specify
.\scripts\sync-upstream.ps1 -Ref <ref>    # atualiza upstream/, upstream-sh/, VERSION e sync/
.\scripts\translate-pending.ps1           # traduz sync/pending.json via `claude -p` e valida
.\scripts\translate-pending.ps1 -File .claude/skills/speckit-plan/SKILL.md   # um arquivo; não limpa pending.json
.\scripts\translate-pending.ps1 -PromptsOnly   # só grava os prompts
.\scripts\new-project.ps1 -Name <dir>     # specify init + apply
.\scripts\apply.ps1 -ProjectPath <dir>    # aplica sobre um projeto existente
```

- Se a política de execução bloquear: `powershell -ExecutionPolicy Bypass -File <script>`.
- `sync-upstream.ps1` reinstala a `specify` global via `uv`; use `-NoInstall` para manter a instalada.
- `validate.ps1` não aceita filtro por arquivo e não exercita `apply`/`new-project`. Para testar esses, aplique em um projeto temporário gerado com `specify init`.

## Arquitetura

Fluxo: `specify init` temporário → comparação com `upstream/` → diffs em `sync/<versão>-<commit>/` + `sync/pending.json` → tradução incremental em `ptbr/` → `validate.ps1` → `apply` nos projetos.

- `upstream/`: originais em inglês (variante `ps`), base dos diffs e da validação. Escrito pelo sync; não editar à mão.
- `upstream-sh/`: skills originais da variante `sh`, usados só para validar a derivação.
- `ptbr/`: tradução canônica, sempre na variante `ps`. A variante `sh` não é armazenada: é derivada ao aplicar, convertendo apenas os trechos entre crases que começam com `.specify/scripts/powershell/` (`x.ps1 -RequireTasks` → `x.sh --require-tasks`).
- `scripts/common.ps1`: lista `$UpstreamFiles` e helpers, carregado por todos os `.ps1`.
- `VERSION`: versão e commit do upstream acompanhados. `apply` recusa projeto gerado por outra versão, salvo com `-Force`.
- `.github/workflows/sync-upstream.yml`: toda segunda-feira roda o sync e abre PR se houver mudança. A tradução normalmente é feita depois, localmente, na branch do PR.

## Partes que precisam mudar juntas

- **Lista de arquivos**: `$UpstreamFiles` em `common.ps1` e `UPSTREAM_FILES` em `apply.sh` são cópias. Um skill novo exige também o original em `upstream/` e `upstream-sh/`, a tradução em `ptbr/` e a menção em `ptbr/CLAUDE.md`.
- **Conversão ps → sh**: `Convert-SkillToShVariant` em `common.ps1` e `to_sh_variant` (perl) em `apply.sh`. O validador só testa a versão PowerShell.
- **Lógica de uso diário**: `apply.ps1`/`apply.sh` e `new-project.ps1`/`new-project.sh` são pares.
- **Títulos de seção**: um comando procura a seção que outro gerou, então o mapa em `ptbr/CLAUDE.md`, os templates, os skills e os títulos fixos em `validate.ps1` devem coincidir.
- **Bloco "Idioma de saída (obrigatório)"**: presente em cada skill, logo após o frontmatter, e embutido no prompt de `translate-pending.ps1`.
- **Constituição**: `ptbr/.specify/memory/constitution.md` e `ptbr/.specify/templates/constitution-template.md` devem ser idênticos.

## Regras de tradução

Glossário, tokens literais e mapa de títulos estão em `ptbr/CLAUDE.md`; escolhas por skill, em `DECISOES.md`. Consulte ambos antes de editar `ptbr/` e registre escolhas novas em `DECISOES.md`.

- Ao atualizar uma tradução, aplique só o que o diff do upstream mudou; não retraduza o resto.
- No frontmatter, traduza apenas os valores de `description` e `argument-hint`.
- O validador compara contagens e conjuntos (`$ARGUMENTS`, `NEEDS CLARIFICATION`, cercas de código, comandos `/speckit-*`, IDs). Citar um desses tokens a mais na tradução já causa falha.

## Restrições dos scripts

- Os `.ps1` devem funcionar no Windows PowerShell 5.1 e no 7+ (o CI usa `pwsh` no Linux). Mantenha-os em UTF-8 **com BOM**, senão o 5.1 corrompe os acentos.
- Leia e grave conteúdo com `Read-Utf8`/`Write-Utf8` (grava sem BOM) e chame programas externos cuja saída será capturada com `Invoke-Native`, que contorna o tratamento de stderr como erro.
- Os `.sh` de uso diário não podem depender de PowerShell; só bash, perl e utilitários padrão.
- Todos os arquivos usam LF (`.gitattributes`).
