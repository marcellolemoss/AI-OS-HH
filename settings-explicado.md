# Settings do Claude Code: o que cada chave faz e o que recomendo

> Os dois arquivos desta pasta são a configuração de referência, limpa de caminho e permissão pessoal. **Não copie por cima dos seus:** use o `prompt-configurar-settings.md`, que pede ao Claude para mesclar com o que você já tem e mostrar o diff antes de gravar. Chaves conferidas na documentação oficial do Claude Code (captura de 2026-11-20).

## Onde cada arquivo mora e quem vence

| Arquivo | Vale para | Caminho |
|---|---|---|
| `settings.json` de usuário | Toda sessão, em qualquer pasta | `C:\Users\<USUARIO>\.claude\settings.json` |
| `settings.json` de projeto | Quem abrir aquela pasta (vai para o git, se houver) | `<WORKSPACE>\.claude\settings.json` |
| `settings.local.json` de projeto | Só você, naquela pasta | `<WORKSPACE>\.claude\settings.local.json` |

**Precedência:** gerenciado pela empresa > flag de linha de comando > local do projeto > projeto > usuário. Listas de permissão **se somam** entre arquivos; entre elas vale `deny`, depois `ask`, depois `allow`. Variáveis de `env` resolvem uma a uma.

## `settings.json` de usuário

| Chave | O que faz | Recomendação |
|---|---|---|
| `$schema` | Valida o arquivo e dá autocomplete no VS Code | Manter |
| `cleanupPeriodDays` | Dias até apagar transcript de sessão antiga (default 30). Sessão apagada some do `/resume` | **180**, para conseguir retomar conversa antiga |
| `syncClaudeAiSkills` / `syncClaudeAiPlugins` | `false` para de baixar skills e plugins da conta claude.ai para o Claude Code | **`false`** se você mantém skills no workspace: evita duas versões da mesma skill brigando |
| `env.PYTHONUTF8` | Faz o Python ler e gravar UTF-8 no Windows; evita erro de `cp1252` em acento | **`"1"`**, essencial no Windows |
| `permissions.allow` | Ferramentas que rodam sem pedir aprovação | Só o que você usa toda hora. Os três da referência são do app desktop (organizar e arquivar sessões) |
| `permissions.ask` com `"Artifact"` | Pergunta antes de publicar uma página no claude.ai, em qualquer modo | **Manter** se trabalha com dado sensível: nada vira link sem você ver |
| `permissions.defaultMode` | Modo de permissão inicial: `default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions` | **`auto`** (veja abaixo). Só vale no arquivo de usuário |
| `model` | Modelo inicial (`opus`, `sonnet` ou ID) | **`opus`** para trabalho de análise e documento. Troca na sessão com `/model` |
| `modelSettings` | Effort por modelo. É o que vale nos modelos novos (Opus 5.5 ignora o `effortLevel` solto) | **`high`** para Opus e Sonnet. Cuidado: `/effort` grava aqui, então um teste com `xhigh` vira default permanente |
| `enabledPlugins` / `extraKnownMarketplaces` | Plugins ligados e de onde vêm. A referência liga o `impeccable` (design de interface e HTML) | Opcional. Plugin é código de terceiro: leia antes de instalar |
| `tui` | `"fullscreen"`: interface do terminal em tela cheia, sem piscar | Opcional; só afeta o terminal |
| `autoMemoryEnabled` | `false` desliga a memória automática, em que o Claude anota coisas sozinho numa pasta escondida | **`false`** se você usa `CLAUDE.md` e `MEMORY.md`: a memória fica num lugar só, que você lê e edita |
| `claudeMdExcludes` | Caminhos de `CLAUDE.md`/`AGENTS.md` que o Claude não deve carregar | Usar se houver um `AGENTS.md` de outra ferramenta (Codex) na sua home |
| `idleCompaction` | `false` impede o Claude de resumir sozinho uma conversa longa parada há cerca de 1 hora | **`false`**: você perde detalhe sem perceber quando ele resume |
| `agentPushNotifEnabled` / `inputNeededNotifEnabled` | Notificação no celular quando o Claude termina ou espera resposta. Precisa do Remote Control ligado | `true` se usa o app no celular |
| `workflowKeywordTriggerEnabled` | `false` impede a palavra "ultracode" no prompt de disparar um workflow com muitos agentes (caro) | **`false`** |

**Saiu da referência:** a variável `CLAUDE_CODE_PLUGIN_DIRS` (os mods são opcionais; ver `03. Sistema/Dev/claude-mods/README.md`), uma permissão de site pessoal no Claude in Chrome e o plugin do Cloudflare. O `effortLevel` solto também saiu, porque os modelos atuais o ignoram.

### Sobre o modo `auto`

Um classificador revisa cada ação (comando, acesso à rede) e bloqueia o que vai além do pedido, infraestrutura desconhecida ou sinal de injeção de prompt. Pede muito menos aprovação que o `default`. Riscos: não é garantia de segurança; "não faça X" dito no chat pode se perder quando a conversa é resumida, então regra firme vai em `permissions.deny`; três bloqueios seguidos pausam o modo. Se preferir aprovar tudo à mão, use `default`.

## `settings.local.json` do projeto

| Chave | O que faz | Recomendação |
|---|---|---|
| `permissions.allow` | Comandos liberados só nesta pasta. `Bash(cmd *)` e `PowerShell(cmd *)` usam `*` como curinga; sem `*`, é o comando exato. `Read(//c/Users/...)` libera leitura fora do workspace (no Windows, `C:\` vira `//c/`) | Os quatro da referência são **exemplos com placeholder**: troque ou apague. O Claude costuma acrescentar regras aqui quando você aprova algo "sempre" |
| `outputStyle` | Estilo de resposta: `Concise`, `Explanatory`, `Learning`, `Proactive` | **`Concise`**: resposta curta, resultado primeiro |
| `claudeMdExcludes` | Pastas cujo `CLAUDE.md`/`AGENTS.md` não deve entrar (ex.: documentação baixada que traz um `CLAUDE.md` de exemplo) | Opcional |

O `settings.local.json` entra sozinho na lista de ignorados do git na primeira vez que o Claude o grava.

## Chaves que valem a pena conhecer (não estão na referência)

- `language`: idioma padrão das respostas.
- `permissions.deny`: regra que nunca passa, nem no modo `auto` (ex.: `"Bash(rm -rf *)"`).
- `permissions.additionalDirectories`: pastas fora do workspace que o Claude pode usar.
- `statusLine`: linha de status no terminal (modelo, contexto usado).
- `attribution`: texto que o Claude põe em commit e pull request.

No app desktop, `/config` não abre esta tela: edita-se o arquivo, ou se pede ao Claude com o prompt desta pasta.
