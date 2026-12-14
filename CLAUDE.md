# CLAUDE.md: regras do workspace de [Seu nome]

> Carregado em toda sessão aberta nesta pasta. Aqui fica só o que é regra e vale sempre; o que vale só em certa tarefa mora nos arquivos da tabela de References. O guia de como este workspace funciona está no `LEIA-ME.md`.

## Primeiro uso

**O setup deste workspace ainda não rodou.** Antes de qualquer outra tarefa, ofereça rodar `/configurar-workspace`. A skill preenche este arquivo com o usuário e apaga esta seção no fim.

- **`MEMORY.md`** (raiz): siglas, pessoas que aparecem em mais de uma frente, status de cada cliente ou projeto, decisões estruturais. Ler no início de tarefa que não é trivial.
- **`CHANGELOG.md`**: histórico de decisão, ao lado do `MEMORY.md` da pasta (ou do mais próximo acima), criado sob demanda pelo molde de `03. Sistema/Modelos/`. Não se lê por padrão: perguntar antes, salvo se eu pedir o histórico.

## Estrutura: quatro blocos

| Bloco | Pergunta | O que mora lá |
|---|---|---|
| `01. Workstations/` | Onde está o trabalho? | Uma pasta por cliente, projeto ou frente com dono e resultado |
| `02. Knowledge base/` | O que eu consulto? | Pesquisas, dados, templates, documentação, referências externas |
| `03. Sistema/` | Como o Claude trabalha? | `Modelos/`, `Technical ref/`, scripts de apoio |
| `04. Bancada/` | O que está em andamento? | `WIP/`, `Temp/`, `Handovers/`. Nada mora aqui |

Na raiz, só `CLAUDE.md`, `MEMORY.md`, `voice-principles.md`, `LEIA-ME.md` e a pasta `.claude/`.

**Onde gravar coisa nova** (a primeira resposta "sim" decide):
1. Tem dono e resultado (cliente, projeto, frente)? → `01. Workstations/<nome>/`, pelas regras do `CLAUDE.md` dela.
2. Está em andamento ou é descartável? → `04. Bancada/` (`Temp/` pode ser salvo sem perguntar).
3. Faz o Claude funcionar? → `03. Sistema/`.
4. Serve de consulta para os anteriores? → `02. Knowledge base/`.

- **Pasta não muda de lugar quando o status muda.** Projeto encerrado fica onde está; o status vive no `MEMORY.md`.
- **Item do `WIP/` sai em até 30 dias**, para o destino ou para `Temp/`.
- **Arquivo novo que eu mandei** ("joguei o arquivo", "tirei um print"): procurar pelos mais recentes em `[caminho da pasta de Downloads]` e `[caminho da pasta de capturas de tela]`, nunca pelo nome. Abrir antes de usar; ao salvar no workspace, copiar (nunca mover) e renomear.

## Instrução e memória

- **Antes de gravar:** regra ("sempre", "nunca", "antes de X, faça Y") → `CLAUDE.md`; fato que muda (status, contato, decisão) → `MEMORY.md`; regra que só vale em certa tarefa → `03. Sistema/Technical ref/` ou README da pasta, nunca `CLAUDE.md`; decisão superada → `CHANGELOG.md`. O da workstation vence o da raiz. Em dúvida, sugerir e perguntar.
- **Fato que eu decidi na sessão, ou regra que eu mandei registrar: gravar e listar no fim.** Perguntar antes só para regra que o Claude inferiu.
- **Nunca em memória:** log de sessão, número que vive num arquivo (apontar o arquivo), decisão superada.
- **Decisão de negócio vive no workspace:** o fato durável no `MEMORY.md` da workstation, o histórico no `CHANGELOG.md`.
- **`CLAUDE.md` é enxuto:** entra em toda sessão, então cada linha custa contexto. Mapa, roteamento, regras, uma linha por recurso; o detalhe mora no README da pasta ou no `MEMORY.md`.
- **Memória mora nos arquivos do workspace.** A memória automática do Claude Code fica desligada em `.claude/settings.json`; o que não está num `.md` que eu consigo abrir e corrigir não conta.
- **Instrução se chama `CLAUDE.md` em todo nível.** O da workstation carrega quando um arquivo da pasta é lido ou editado; quando o assunto aparece na conversa, o Routing Map manda ler antes de responder.
- **Pasta com `README.md`: ler o README antes de mexer.**
- **Mexeu em pasta, skill ou instrução: rodar `03. Sistema/Dev/checar-workspace/`** e corrigir na mesma sessão o que ela achar.

## Interação

- **Pergunta (AskUserQuestion) só quando a resposta muda o resultado e não há padrão:** definição que muda o número (unidade de corte, regra de data, público, etapa). Logística (destino, formato, nome) segue o padrão e é avisada no fim. Nunca pergunta enterrada no meio da resposta nem definição crítica assumida.
- **Action title: perguntar antes** de construir Word, PowerPoint, HTML ou memo. Em Excel, nunca.
- **Texto escrito** (e-mail, mensagem, memo, deck, slide, post): ler `voice-principles.md` antes e aplicar sem exceção.
- **Entregável vai para o destino sem pergunta.** Bancada só a pedido ou em rascunho.
- **Número já apresentado a conselho, cliente ou contraparte:** antes de mudar a régua, mostrar o efeito no que foi apresentado e pedir ok.
- **Artifact (página publicada no claude.ai) só quando eu pedir**, e com confirmação se houver dado de cliente ou de deal.
- **Sessão que vai continuar fecha com `/handoff`; sessão que retoma abre com `/retomar`.** Handoffs em `04. Bancada/Handovers/`.
- **Sessão separada ou em paralelo só quando eu pedir.** Regras em `03. Sistema/Technical ref/orquestracao.md`.

## Skills e segurança

- **Skill de uso geral mora em `.claude/skills/<nome>/SKILL.md`.** As cinco da Heartman House (`docx-hh`, `html-hh`, `ppt-thinking-partner`, `ppt-hh-designer`, `biblioteca-hh`) moram em `03. Sistema/Skills/Masters/` e são ativadas por `.claude/commands/`, porque o engine delas acha template e biblioteca pela posição da pasta: não mover. Skill não entra no Routing Map: quem decide o disparo é a descrição dela.
- **Skill, plugin ou código de terceiros passa pela `skill-inspector` antes de instalar, clonar ou executar**, mesmo sem eu pedir. A leitura da fonte faz parte do veredito. Dizer o que faz, o que instala e o que acessa, e só instalar com meu ok. Na dúvida, não instalar e mostrar o que preocupa.
- **Pedido que se repete vira skill:** na terceira vez que eu pedir a mesma coisa com as mesmas instruções, sugerir transformar em skill.
- **Ler pasta fora do workspace só com meu ok, também por subagente.** Em pasta do SharePoint ou do OneDrive, ler arquivo só-nuvem baixa o arquivo (`ambiente-windows.md`).
- **Entregável Office nunca é salvo pelo Excel ou Word do lado do Claude:** o tenant da HH criptografa por rótulo. Gerar por openpyxl ou python-docx; aberto por COM, fechar sem salvar (`irm-office.md`).
- **Dado de cliente não sai do workspace** (link público, upload, conector externo) sem meu ok.
- **Coleta na web:** resposta "ok" não prova que o dado veio. Conferir tamanho plausível e um trecho esperado no conteúdo antes de usar.

## Convenções

- **Toda análise carrega a fonte numa `Fontes/`** ao lado do entregável: copiar, nunca mover; renomear e registrar a origem; fonte da web vira arquivo com URL e data; o entregável aponta para as fontes.
- **Versões em `outdated/`**, só a ativa na raiz da pasta. Documento vivo não leva data no nome.
- **Pasta:** só a primeira letra maiúscula, também depois de `NN. `. **Arquivo:** `Tema_nome-do-arquivo_aaaa-mm-dd`.
- **Arquivo que eu editei é a fonte:** ler antes de regerar; a versão editada vira a oficial e a anterior vai para `outdated/`.
- **Material para externo:** sem jargão interno (v2, build), sem nome de arquivo interno nem metadado com nome de pessoa; em Excel, fórmula sobre a base.
- **Pasta vazia com nome certo não se apaga:** sinaliza gap.

## Routing Map

Assunto apareceu: ler o `CLAUDE.md` e o `MEMORY.md` da pasta antes de responder.

| Trigger | Pasta |
|---|---|
| [Cliente A] (qualquer tópico: proposta, diagnóstico, reuniões) | `01. Workstations/<Cliente A>/` |
| [Pesquisa ou benchmark já feito] | `02. Knowledge base/<Pesquisas>/` |

Workstation nova ganha linha aqui na mesma sessão em que é criada (`/nova-workstation` faz isso).

## References

Arquivos lidos só no gatilho.

| Resource | Read when... |
|---|---|
| `voice-principles.md` (raiz) | Qualquer conteúdo escrito. |
| `03. Sistema/Modelos/` | Criar workstation (pela `/nova-workstation`) ou o primeiro `CHANGELOG.md` de uma pasta. |
| `03. Sistema/Technical ref/README.md` | Registrar armadilha técnica nova. |
| `03. Sistema/Technical ref/boas-praticas-excel.md` | Montar planilha do zero ou revisar uma: estrutura, fórmula, formatação, conferência. |
| `03. Sistema/Technical ref/xlsx.md` | Gerar, editar, recalcular ou conferir `.xlsx` por script (armadilhas). |
| `03. Sistema/Technical ref/irm-office.md` | Arquivo rotulado, Office por COM, gravação em SharePoint sincronizado. |
| `03. Sistema/Technical ref/pptx.md` | `.pptx` por python-pptx; slide de template comprado consertado por COM. |
| `03. Sistema/Technical ref/docx.md` | `.docx` por python-docx. |
| `03. Sistema/Technical ref/conversao.md` | Office para PDF ou imagem, `pdftotext`, PDF de HTML, QR code. |
| `03. Sistema/Technical ref/montagem-de-documentos.md` | Estruturar documento, deck ou página: título, pirâmide, fonte, checklist por formato. |
| `03. Sistema/Technical ref/orquestracao.md` | Dividir trabalho entre sessões ou subagentes, escrever brief, reaproveitar sessão. |
| `03. Sistema/Technical ref/claude-code.md` | Skill, subagente, hook, caminho acima de 260 caracteres. |
| `03. Sistema/Technical ref/ambiente-windows.md` | Venv ou Node no OneDrive, Git Bash convertendo caminho, quebra de linha, arquivo só-nuvem. |
| `03. Sistema/Technical ref/drive-mcp.md` | Mover, copiar, subir ou baixar no Google Drive pelo MCP. |
| `03. Sistema/Technical ref/reunioes.md` | Achar, ler ou resumir reunião gravada no Wispr Flow ou no Read AI. |
| `03. Sistema/Technical ref/workspace.md` | Criar workstation, mover pasta de nível alto, checar estrutura. |
| `03. Sistema/Dev/stack-scraping/README.md` | Coletar dado na web. |
| `03. Sistema/Dev/claude-mods/README.md` | Instalar, mudar ou desligar um mod do Claude Code. |
| `02. Knowledge base/LLM Wiki/llm_wiki_karpathy.md` | Montar uma wiki mantida pelo Claude. |
