> **Arquivo real do workspace de origem, limpo.** Serve de exemplo de como cada regra fica num caso real. As regras daqui não valem para o seu workspace: o seu é o de `workspace/`. Trechos cortados estão marcados com [cortado].

# Changelog · raiz

> Histórico de decisões superadas. Não é lido por default: ver a regra no `AGENTS.md` raiz. O estado vigente vive no `MEMORY.md` desta pasta.

### 2026-11-02 · Decisão de negócio: da base Decisões do gerenciador de tarefas de volta ao AI OS
**Antes:** desde 2026-11-01, decisão de negócio vivia na base Decisões do painel do gerenciador de tarefas, com racional e reunião de origem; o monitor das 9h sugeria as linhas e o `MEMORY.md` da workstation recebia só o fato durável. **Passou a:** a base saiu de lá (estava vazia e foi para a lixeira) e decisão de negócio vive no AI OS: o fato durável no `MEMORY.md` da workstation, o histórico no `CHANGELOG.md`. **Por quê:** pedido do Felipe em 2026-11-02, ao ajustar o painel: a base não era relevante lá e o registro já existe no AI OS. Estado vigente no `AGENTS.md` raiz, seção Instrução e memória.

### 2026-10-19 · Teto de tamanho do AGENTS.md removido
**Antes:** a reestruturação de 2026-10-18 fixou teto para `AGENTS.md` (raiz 10 KB, workstation 8 KB), conferido pela checagem 4 da `checar-workspace`; passou do teto, o detalhe descia para o README da pasta ou para o `MEMORY.md`. **Passou a:** nenhum `AGENTS.md` tem teto, a raiz incluída; segue a disciplina de conteúdo (mapa, roteamento, regras, uma linha por recurso) sem número. A checagem de teto saiu do `checar.py`. **Por quê:** decisão do Felipe em 2026-10-19, ao revisar os pendentes da varredura. Estado vigente no `AGENTS.md` raiz, seção Instrução e memória.

### 2026-10-18 · Teto de tamanho do MEMORY.md removido
**Antes:** a reestruturação do mesmo dia fixou teto de 15 KB para todo `MEMORY.md`, conferido pela `checar-workspace`. **Passou a:** o teto vale só para `AGENTS.md` (raiz 10 KB, workstation 8 KB); `MEMORY.md` não tem teto. **Por quê:** decisão do Felipe. As dietas já feitas não foram desfeitas.

### 2026-10-18 · Referência técnica: de um arquivo só para um arquivo por tema
**Antes:** toda a referência técnica vivia no `TECHNICAL_REF.md` da raiz, com 13 seções e 100 KB, e qualquer tarefa de planilha carregava o arquivo inteiro. **Passou a:** oito arquivos em `Technical ref/` (`xlsx`, `irm-office`, `pptx`, `docx`, `conversao`, `drive-mcp`, `claude-code`, `ambiente-windows`), cada um com linha própria na References do `AGENTS.md`. A seção de baixar PDF de site institucional foi para o §15 do `06. Dev/MEMORY.md`. O `TECHNICAL_REF.md` virou índice que leva cada § antigo ao arquivo novo, e a versão monolítica está em `Technical ref/outdated/`. **Por quê:** carregar só o tema que a tarefa toca. O texto foi movido sem alteração, salvo as referências cruzadas entre seções.

### 2026-09-03 · Artifact: de "publicar sempre" para "só quando o Felipe pedir"
**Antes:** a regra de 2026-08-26 dizia "sai publicado como artifact, sempre". **Passou a:** entregável em `.html` é salvo na pasta de destino e só é publicado com a ferramenta Artifact quando o Felipe pedir o link, sem perguntar a cada rodada. **Por quê:** a regra antiga gerava pergunta ou publicação desnecessária em toda peça.

### sem data · Janela de 1M no settings
**Antes:** o `model` do `~/.claude/settings.json` levava o sufixo `[1m]`, que fixava a janela de 1M. **Passou a:** o sufixo saiu e a janela de 1M não é mais fixada no settings. **Por quê:** não informado no texto original.

[cortado: demais entradas]
