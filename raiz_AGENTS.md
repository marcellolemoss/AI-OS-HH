> **Arquivo real do workspace de origem, limpo.** Serve de exemplo de como cada regra fica num caso real. As regras daqui não valem para o seu workspace: o seu é o de `workspace/`. Trechos cortados estão marcados com [cortado].

# AGENTS.md: regras do workspace

> Carregado em toda sessão pela ponte `CLAUDE.md`. Só o que é prescritivo e vale sempre; o condicional mora nos arquivos de References.

- **`MEMORY.md`** (raiz): entidades, pessoas transversais, decisões estruturais. Ler no início de tarefa não-trivial.
- **`CHANGELOG.md`**: histórico de decisão, ao lado do `MEMORY.md` da pasta (ou do mais próximo acima), criado sob demanda. Não se lê por default: perguntar antes, salvo se o Felipe pedir o histórico.

## Estrutura: quatro blocos

| Bloco | Pergunta | O que mora lá |
|---|---|---|
| `01. Workstations/` | Onde está o trabalho? | Uma pasta por entidade ou frente com dono e resultado |
| `02. Knowledge base/` | O que eu consulto? | Wikis, docs oficiais espelhadas, pesquisas, dados, templates, referências externas |
| `03. Sistema/` | Como o Claude trabalha? | Skills, `Dev/`, `Technical ref/`, utilitários, automações, evolução das skills de deck |
| `04. Bancada/` | O que está em andamento? | `WIP/`, `Temp/`, `Handovers/`. Nada mora aqui |

Na raiz, só os arquivos de instrução e as pastas das ferramentas (`.claude/`, `.agents/`, `.impeccable/`). Mapa até o nível 3: `03. Sistema/Technical ref/workspace.md`.

**Onde gravar coisa nova** (a primeira resposta "sim" decide):
1. Tem dono e resultado (empresa, deal, frente)? → `01. Workstations/<entidade>/`, pelo roteamento do `AGENTS.md` dela.
2. Está em andamento ou é descartável? → `04. Bancada/` (`Temp/` pode ser salvo sem perguntar).
3. Faz o Claude funcionar? → `03. Sistema/`.
4. Serve de consulta para os anteriores? → `02. Knowledge base/`.

- **Pasta não muda de lugar quando o status muda.** O status vive no `MEMORY.md`.
- **Item do WIP sai em até 30 dias**, para o destino ou para `Temp/`.
- **Material novo do Felipe** ("joguei o arquivo", "tá nos downloads"): `C:\Users\<usuario>\OneDrive - <empresa>\Download\`, pelos mais recentes (`ls -la --time-style=long-iso | sort -k6 | tail`), nunca por nome.
- **Screenshots** ("tirei um print"): `C:\Users\<usuario>\OneDrive - <empresa>\Imagens\Capturas de Tela\`, pelos mais recentes; abrir antes de usar; copiar (nunca mover) e renomear ao salvar.

## Instrução e memória

- **Antes de gravar:** prescritivo → `AGENTS.md`; fato mutável → `MEMORY.md`; condicional → `Technical ref/` ou README da pasta, nunca `AGENTS.md`. O da workstation vence o da raiz. Em dúvida, sugerir e perguntar.
- **Nunca em memória:** log de sessão, número que vive num arquivo, decisão superada (vai para o `CHANGELOG.md`).
- **Decisão de negócio vive no AI OS:** o fato durável no `MEMORY.md` da workstation, o histórico no `CHANGELOG.md`.
- **`AGENTS.md` é enxuto, sem teto de tamanho:** mapa, roteamento, regras, uma linha por recurso; o detalhe mora no README da pasta ou no `MEMORY.md`.
- **Fato que o Felipe decidiu na sessão, ou regra que ele mandou registrar: gravar e listar no fim.** Perguntar só para regra inferida pelo Claude.
- **Instrução se chama `AGENTS.md` em todo nível.** A raiz tem a ponte `CLAUDE.md` (`@AGENTS.md`); nunca criar outro `CLAUDE.md` no workspace, salvo material de ensino. O `AGENTS.md` de workstation entra pelo Routing Map e o mod `guarda-workspace` cobra a leitura.
- **Mexeu em pasta, skill ou instrução: rodar `03. Sistema/Dev/checar-workspace/`.** Roda sozinha na publicação de sexta.

## Interação

- **Pergunta (AskUserQuestion) só quando a resposta muda o resultado e não há default:** definição que muda o número (unidade de corte, regra de data, público, etapa). Logística (destino, formato, nome) segue o default e é avisada no fim.
- **Texto escrito** (copy, mensagem, email, deck, slide, memo, post): ler `voice-principles.md` antes e aplicar sem exceção.
- **Entregável vai para o destino sem pergunta.** Bancada só a pedido ou em rascunho.
- **Número já apresentado a conselho ou contraparte:** antes de mudar a régua, mostrar o efeito no que foi apresentado e pedir ok.
- **Artifact só quando o Felipe pedir.** O `.html` fica na pasta de destino e se entrega pelo caminho. Com pedido, o arquivo segue como fonte e republicar o mesmo caminho mantém a URL. Material de deal, cap table, NBO ou dado pessoal: confirmar antes mesmo com pedido.
- **Sessão que continua fecha com `/handoff`; sessão que retoma abre com `/retomar`.** Handoffs em `04. Bancada/Handovers/`.

## Ferramentas e segurança

- **Código de terceiros passa pelo `skill-inspector` antes de instalar, clonar ou executar**, mesmo sem pedido. Score sozinho não decide; a leitura da fonte faz parte do veredito.
- **Skill mora só em `03. Sistema/Skills/Masters/`**, ativada por `.claude/commands/<skill>.md`. Sync do claude.ai desligado, não religar sem pedido; skill da Anthropic nunca se sobrescreve direto (`claude-code.md`).
- **Web:** descoberta pelo WebSearch; leitura pela escada de `03. Sistema/Dev/MEMORY.md` (o índice diz qual arquivo de `Dev/Ref/` ler). HTTP 200 não prova o dado: vale o portão de sanidade. Firecrawl hospedado saiu (2026-08-15): não sugerir; a lib local `anydoc` é exceção.
- **API ou MCP antes do navegador.** Conector fora do ar: pedir ao Felipe para religar.
- **Google Drive pelo MCP é o da [investida].** Arquivo da HH vive no OneDrive/SharePoint.
- **Slack pelo MCP é o workspace da HH.** Conta da [investida] aparece como externa (Slack Connect).
- **Ler conteúdo fora do workspace só com ok do Felipe, também por subagente.** `grep`, `find`, `cat` ou script sobre `C:\Users\<usuario>\<biblioteca sincronizada>`, a raiz do `OneDrive - <empresa>`, pasta irmã ou a home: arquivo só-nuvem baixa ao ser lido. Fora do workspace, nada em segundo plano.
- **Entregável Office nunca é salvo pelo Excel ou Word do lado do Claude** (o tenant criptografa por rótulo). Gerar por openpyxl/python-docx; aberto por COM, fechar sem salvar.
- **GitHub é espelho privado, atualizado só pelo `/publicar-github`** (sozinho na sexta às 17h; manual só com ok). Terceiro instalado, atualizado ou removido entra no `03. Sistema/Dev/github-sync/repo/TERCEIROS.md` na mesma sessão.

## Convenções

- **Toda análise carrega a fonte numa `Fontes/`** ao lado do entregável: copiar, nunca mover; renomear e registrar a origem; fonte da web vira arquivo com URL e data; o entregável aponta para as fontes. Fonte pesada: README com caminho, data, filtros e linhas.
- **Versões em `outdated/`**, só a ativa na raiz. Documento vivo não leva data no nome.
- **Arquivo editado pelo Felipe é a fonte:** ler antes de regerar; a versão editada vira oficial e a anterior vai para `outdated/`.
- **Material para externo (Excel ou documento):** sem jargão interno (v2, build), sem nome de arquivo interno nem metadado com o nome do Felipe; em Excel, fórmula sobre a base. Detalhe: `xlsx.md`, bloco "Excel para externo".
- **Pasta:** só a primeira letra maiúscula, também depois de `NN. `. **Arquivo:** `Tema_nome-arquivo_aaaa-mm-dd`; não renomear arquivo antigo só por isso.
- **Pasta vazia com nome certo não se remove:** sinaliza gap.

## Routing Map

Tópico apareceu: ler o `AGENTS.md` e o `MEMORY.md` da pasta antes de responder.

| Trigger | Pasta |
|---|---|
| [Investida: nome, siglas, pessoas-chave, codinomes das frentes] | `01. Workstations/[Investida]/` |
| [Deal: nome e codinome] | `01. Workstations/[Deal]/` |
| Fundo (IC memo, teses, sourcing, track record, triagem de teaser) | `01. Workstations/Fundo/` |
| IA na HH: workshops, treinamentos, nested sessions | `01. Workstations/IA/` |
| [Vida pessoal] | `01. Workstations/Pessoal/` |
| Subir na wiki, "o que já li sobre X?", boa prática de IA | `02. Knowledge base/General knowledge wiki/` |
| Comportamento exato do Claude Code | `02. Knowledge base/Claude Code Wiki/` |
| Comportamento exato do Cowork (e do claude.ai e do Desktop: Customize, connectors, plugins, tarefas agendadas) | `02. Knowledge base/Claude Cowork Wiki/` |
| Comportamento exato do Codex | `02. Knowledge base/Codex Wiki/` |
| Pesquisa ou roteiro já feito | `02. Knowledge base/Pesquisas/` |
| Método de slides com IA, evolução das skills de deck | `03. Sistema/AI Deck Building/` |

Nas quatro wikis, `index.md` primeiro; o `README-manutencao.md` de cada uma só em re-sync, lint, ingestão ou edição de página. Workstation nova ganha linha aqui; skill não entra.

## References

Arquivos de tema em `03. Sistema/Technical ref/`, lidos só no gatilho.

| Resource | Read when... |
|---|---|
| `voice-principles.md` (raiz) | Qualquer conteúdo escrito. |
| `xlsx.md` | Gerar, editar, recalcular ou conferir `.xlsx`. |
| `irm-office.md` | Arquivo rotulado, Office por COM, gravação em SharePoint sincronizado. |
| `pptx.md` | `.pptx` por python-pptx; slide de template comprado consertado por COM. Armadilhas do engine da `ppt-hh-designer`: `references/armadilhas-engine.md` da skill. |
| `docx.md` | `.docx` por python-docx. |
| `conversao.md` | Office para PDF ou imagem, `pdftotext`, PDF de HTML, QR code. |
| `drive-mcp.md` | Mover, copiar, subir ou baixar no Google Drive pelo MCP. |
| `claude-code.md` | Skill (mover, empacotar, atualizar), subagente, hook do impeccable, modelo, caminho acima de 260 caracteres. |
| `ambiente-windows.md` | Venv ou Node no OneDrive, Git Bash convertendo caminho, quebra de linha, arquivo só-nuvem baixado por leitura, `.md` reescrito sozinho. |
| `reunioes.md` | Reunião passada (achar, ler ou resumir), do Wispr Flow ou do Read AI. |
| `workspace.md` | Criar workstation, mover pasta de nível alto, checagem de estrutura. |
| `cloudflare.md` | Publicar no Cloudflare, Wrangler ou `cf`, plugin e MCP do Cloudflare. |
| `03. Sistema/Dev/MEMORY.md` | Extração web (o índice diz qual arquivo de `Dev/Ref/` ler); baixar vídeo ou áudio (atualizar o yt-dlp antes). |
| `03. Sistema/Dev/skillspector-lab/README.md` | Instalar código de terceiros ou clonar repositório. |
| `02. Knowledge base/Templates/HH_Template-PPT_2025.pptx` | Deck HH no PowerPoint. |
