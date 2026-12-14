# Skills do pack

> O que cada skill faz, onde mora e do que depende. A instalação está no `INSTALAR.md`.

## Skills da Heartman House

Moram em `workspace/03. Sistema/Skills/Masters/`, com atalho em `.claude/commands/`. O engine acha template e biblioteca pela posição da pasta: não mover.

| Skill | O que faz | Quando usar |
|---|---|---|
| `ppt-thinking-partner` | Pensa o deck: enquadra decisão e leitor, storyline em pirâmide, história só pelos títulos, ghost deck com prova e fonte por slide, crítica | Deck do zero, conselho, IC, proposta, "como eu conto isso" |
| `ppt-hh-designer` | Monta e edita o `.pptx` no template HH: design, engine, lint, QA visual | Conteúdo definido: "monta esse slide", "edita o slide 5", ghost deck aprovado |
| `biblioteca-hh` | Mostra até cinco slides da Biblioteca para uma ideia, com print | "Tem slide para mostrar X?" |
| `docx-hh` | Word sobre o template HH: memo, IC memo, relatório, proposta, carta | Documento da casa em Word |
| `html-hh` | Página HTML no design system HH: one-pager A4 com PDF, memo em scroll, dashboard, landing, simulador | Peça lida na tela ou impressa sem Office |

**Deck do zero:** `ppt-thinking-partner`, sua aprovação do ghost deck, `ppt-hh-designer`. Dá para parar no meio e retomar. Conteúdo pronto vai direto ao designer.

| Agente | Skill | Decide |
|---|---|---|
| `hh-deck-storyline` | thinking-partner | A história e a pirâmide |
| `hh-deck-ghost` | thinking-partner | Título, prova, conteúdo e fonte de cada slide |
| `hh-deck-revisor` | thinking-partner | A crítica: leitura fria dos títulos, argumento, números |
| `hh-deck-designer` | hh-designer | O desenho de cada slide, em spec YAML |
| `hh-deck-builder` | hh-designer | Nada: roda o engine, valida, conserta o mecânico |
| `hh-deck-qa` | hh-designer | O que está errado na imagem |

**Recorte da Biblioteca:** vêm a spec e o print dos 225 slides do catálogo. Não vêm os `.pptx` de cada tema, então não dá para abrir o slide da biblioteca no PowerPoint nem regerar o catálogo. Os exemplos internos da `html-hh` ficaram de fora; os esqueletos de todos os formatos estão completos.

## Skills de rotina

| Skill | O que faz |
|---|---|
| `/configurar-workspace` | Entrevista e preenche o workspace. Uma vez, ou para refazer uma parte |
| `/nova-workstation` | Cria pasta, `CLAUDE.md`, `MEMORY.md` e linha no Routing Map |
| `/handoff` | Grava o estado do trabalho, confere caminhos, atualiza o índice, arquiva sessões filhas concluídas |
| `/retomar` | Abre a sessão pelo handoff, confere o que mudou e segue |
| `/arquivar-sessoes` | Arquiva as sessões filhas que terminaram (app desktop) |
| `/revisao-contexto` | Audita os arquivos que instruem o Claude e corrige por ondas. Lê as conversas em `~/.claude/projects/`, só com ok |

## Skills de trabalho

| Skill | O que faz | Depende de |
|---|---|---|
| `humanizer` | Tira marcas de texto de IA | Nada |
| `process-interviewer` | Entrevista até a ideia virar plano | Nada |
| `prompt-master` | Escreve e conserta prompt para qualquer ferramenta de IA (terceiro, MIT) | Nada |
| `conversao-md` | Converte arquivo para Markdown, local | Python, `markitdown`, `firecrawl-anydoc`; OCR opcional |
| `transcrever-audio` | Transcreve áudio e vídeo local | Python e cerca de 1 GB para o modelo (`scripts/setup.ps1`) |
| `youtube-transcript` | Transcrição e resumo de vídeo | Python, `yt-dlp` |
| `dossie-pessoa-fisica` | Dossiê por fonte pública, com selo de confiança por afirmação | Navegação na web; a stack ajuda |
| `skill-creator` | Cria, testa e melhora skill (Anthropic, Apache 2.0) | Python para os testes |
| `skill-inspector` | Audita código de terceiro antes de instalar | Nada; com SkillSpector, mais fundo |

**Dossiê de pessoa:** use para checagem de contraparte com propósito legítimo (deal, contratação com ciência, reunião). Dado pessoal fica no workspace.

## Skills da Anthropic que não vieram

`docx`, `xlsx`, `pptx` e `pdf` são da Anthropic, e a licença não permite redistribuir. O `INSTALAR.md` traz da fonte oficial (plugin `document-skills`). As skills HH usam só o validador delas, pela ponte `_office/`.

## Código em `03. Sistema/Dev/`

| Pasta | O que é |
|---|---|
| `stack-scraping/` | Quatro laboratórios locais de coleta web e as lições medidas; um `setup` por laboratório |
| `checar-workspace/` | Checagem de estrutura, só leitura |
| `claude-mods/` | Dois mods opcionais: bloqueio do auto memory e faixa com botão de handoff |
