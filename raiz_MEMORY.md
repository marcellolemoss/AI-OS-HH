> **Arquivo real do workspace de origem, limpo.** Serve de exemplo de como cada regra fica num caso real. As regras daqui não valem para o seu workspace: o seu é o de `workspace/`. Trechos cortados estão marcados com [cortado].

# MEMORY.md: base de conhecimento transversal

> Entidades, pessoas que aparecem em mais de uma workstation e decisões estruturais do workspace. **Fato de uma workstation só vive no `MEMORY.md` dela**; histórico vive no `CHANGELOG.md`. Complementa o `AGENTS.md` (regras e mapa) e a `03. Sistema/Technical ref/` (armadilhas técnicas, um arquivo por tema).
>
> **Última revisão estrutural:** 2026-11-21.

---

## 1. Decodificador de entidades

| Termo | Significado |
|---|---|
| **HH** | Heartman House: firma (consultoria + fundo) |
| **HHI** | HH Investimentos: braço fundo (Growth Equity, VC, Special Situations) |
| **[Investida]** | [Setor, regime tributário, desde quando, em uma linha] |
| **[Deal]** | [Codinome, status em uma palavra, data e quem informou] |

[cortado: ponteiros de status de cada frente]

---

## 2. Pessoas transversais

Só quem aparece em mais de uma workstation. **Contatos de uma frente específica vivem no `MEMORY.md` dela.**

| Apelido | Nome | Onde | Papel |
|---|---|---|---|
| **[Apelido]** | [Nome completo] | [Workstations em que aparece] | [Papel e o que o Claude precisa saber, por exemplo duas contas no Slack] |

---

## 3. Decisões estruturais do workspace

Só o que segue valendo e não está escrito em outro lugar. O que virou regra mora no `AGENTS.md`; histórico de reorganização mora no `CHANGELOG.md`.

- **Quatro blocos desde 2026-10-18** (decisão do Felipe): cada bloco responde uma pergunta e a raiz tem um teste de roteamento. Nem `AGENTS.md` nem `MEMORY.md` têm teto de tamanho. Mapa até o nível 3 em `03. Sistema/Technical ref/workspace.md`.


- **Pesquisa só de empresa não tem skill dedicada.** A `dossie-pessoa-fisica` cobre a empresa principal do alvo como eixo opcional; `deep-profile` e `market-landscape` estão em `Masters/outdated/`. A `dossie-pessoa-fisica` foi feita para ser compartilhada fora da HH: não carrega caminho nem regra do workspace.

- **O `~/.claude/settings.json` molda toda sessão.** `autoMemoryEnabled: false`; `ask` para a ferramenta `Artifact`; `claudeMdExcludes` para o `AGENTS.md` do Codex na home; sincronização com o claude.ai desligada; e `env.CLAUDE_CODE_PLUGIN_DIRS` carregando os quatro mods de `03. Sistema/Dev/claude-mods/` (`guarda-workspace`, `mods`, `aviso-handoff` e `sessoes`). Código, comandos e limites em `03. Sistema/Dev/claude-mods/README.md`; memória e `CLAUDE.md` em `02. Knowledge base/Claude Code Wiki/02. Wiki/Fundamentos/memoria-e-claude-md.md`.

- **A leitura do `AGENTS.md` de workstation é cobrada pelo mod `guarda-workspace`, não só pedida pelo Routing Map.** Quando `Read`, `Write` ou `Edit` tocam um arquivo com `AGENTS.md` não lido nas pastas acima dele, o mod deixa a chamada passar e entrega esses `AGENTS.md` como contexto (desde 2026-11-20; antes, negava a chamada até a leitura). O mesmo mod nega `Write` e `Edit` no diretório do auto memory. Garante leitura, não obediência, e falha aberto. Limites em `03. Sistema/Dev/claude-mods/README.md`.

---

## 4. Preferências e padrões observados (transversais)

> Padrão específico de uma área vive no `AGENTS.md` daquela workstation.

- **Felipe usa ditado por voz (Wispr Flow).** Mensagem dele pode chegar transcrita: registro mais coloquial, termo técnico grafado errado. Interpretar pela intenção, não pela letra.

