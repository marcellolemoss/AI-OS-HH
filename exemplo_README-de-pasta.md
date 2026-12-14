> **Arquivo real do workspace de origem, limpo.** Serve de exemplo de como cada regra fica num caso real. As regras daqui não valem para o seu workspace: o seu é o de `workspace/`. Trechos cortados estão marcados com [cortado].

# Pacote de instalação das skills de deck: um zip que instala as três skills no Claude Code de quem recebe

> Pedido do Felipe em 2026-11-25, para mandar ao time da HH junto com o toolkit. O que ele pediu: as skills zipadas numa pasta, com as instruções de instalação. O desenho do pacote (abaixo) foi escolha do Claude.

## O que tem aqui

| Caminho | O que é |
|---|---|
| `HH_skills-de-deck.zip` | O que se manda ao time: 535 arquivos, 23 MB. Abre na pasta `Skills de deck HH/` |
| `_build/montar_pacote.py` | Gera o zip a partir dos masters. Rodar de novo quando uma skill, o catálogo ou a biblioteca mudar |
| `_build/conteudo/` | O que entra na raiz do pacote: `LEIA-ME.md` (instruções), `instalar.py` (instalador) e `voice-principles.md` (versão de deck) |
| `HH_exemplos-skills-de-deck.zip` | Os quatro exemplos de `Exemplos/`, para mandar junto: 582 arquivos, 70 MB. Abre na pasta `Exemplos skills de deck HH/` |
| `_build/montar_exemplos.py` | Gera o zip dos exemplos. Rodar de novo quando um exemplo mudar ou entrar um novo |
| `_build/conteudo-exemplos/LEIA-ME.md` | O guia que vai na raiz do zip dos exemplos, escrito para o time |

## O que vai no zip dos exemplos

Pedido do Felipe em 2026-11-25 ("cria um outro zip com os exemplos que montamos"). A primeira versão levava só deck, fontes e os arquivos da `ppt-thinking-partner`; ele pediu o conteúdo inteiro no mesmo dia ("pode colocar tudo lá, não precisa deixar specs de fora").

- **Cada pasta de exemplo vai inteira:** deck, `Fontes/`, `Processo/` com specs, QA, renders, relatórios e `estado.md`, o `outdated/` da Vereda e da Trigal e o `_build/` da Atalaia. Só o cache do Python fica fora. O gabarito das fontes nunca esteve nas pastas e não vai.
- **O `LEIA-ME.md` do zip substitui o `Exemplos/README.md`,** que fala do teste cego e de caminhos do workspace. Traz a tabela dos quatro, o que há em `Processo/`, a história em títulos e os limites.
- **Os arquivos vão como estão.** Os de processo citam o Felipe e caminhos do workspace dele (13 arquivos com o caminho absoluto), e os relatórios de teste contam o que travou nas skills. Para o time da HH isso passa; antes de mandar para fora da HH, limpar ou voltar ao recorte enxuto.

## O que vai dentro do zip

- **As três skills** (`ppt-thinking-partner`, `ppt-hh-designer`, `biblioteca-hh`), como estão em `03. Sistema/Skills/Masters/`, com o template HH e o engine. Ficam fora o cache do Python, as saídas geradas do exemplo do engine e o relatório de criação da `biblioteca-hh`.
- **Da Biblioteca de slides HH, só o que o catálogo cita:** a spec e o print de cada um dos 225 slides (449 arquivos, 23 MB). Os `.pptx` dos temas, os `Processo/` e os `outdated/` não vão.
- **`voice-principles.md` em versão de deck:** tom, estilo de frase, palavras a evitar, padrões de título e de análise e formato. Os registros de Slack e de e-mail do arquivo da raiz, com nomes de pessoas, ficaram fora.
- **`LEIA-ME.md` e `instalar.py`.**

## Como o pacote resolve os caminhos

As skills acham a biblioteca, o catálogo e o `voice-principles.md` a partir de `WORKSPACE`, e o `ativar.py` de cada uma calcula `WORKSPACE` três pastas acima de `Masters/`. O zip repete esses caminhos dentro de `Skills de deck HH/` (`03. Sistema/Skills/Masters/...` e `02. Knowledge base/Templates/Biblioteca de slides HH/...`), então a pasta do pacote faz o papel de `WORKSPACE` e nenhuma linha das skills muda.

O `instalar.py` roda o `ativar.py` das duas skills que têm um, gera o command da `biblioteca-hh`, acrescenta aos três commands a linha que diz onde está `WORKSPACE` e copia tudo para `.claude/commands` e `.claude/agents` do usuário (padrão, vale em qualquer pasta) ou de uma pasta de projeto (`--projeto`). Depois testa: uma busca na biblioteca e a montagem do deck de exemplo.

## O que foi testado, e o que não foi

- **Testado em 2026-11-25:** zip extraído numa pasta limpa fora do OneDrive, instalador rodado com `--projeto` numa pasta de teste. Saíram os 3 commands e os 6 agentes, sem caminho do workspace do Felipe e sem marcador sobrando; a busca devolveu funis com print e o engine montou o deck de exemplo.
- **Não testado:** a instalação no usuário (`~/.claude`), para não duplicar as skills do Felipe; uma corrida das skills numa sessão do Claude Code a partir do pacote; e um computador sem Python ou sem PowerPoint. O primeiro colega que instalar é o teste.

## Limites

- **Windows com PowerPoint.** O engine mede texto com as fontes de `C:/Windows/Fonts`, e a conferência em imagem abre o PowerPoint.
- **A pasta do pacote não muda de lugar** depois de instalada: os commands guardam o caminho. Mudou, roda o instalador de novo.
- **Caminho curto.** O caminho mais longo dentro do zip tem 135 caracteres; o instalador recusa pasta em que o total passe de 250.
- **O toolkit não vai dentro do zip.** Segue ao lado, em `Toolkit skills de deck/HH_toolkit-skills-de-deck.pptx`, com o slide de instalação na página 2.
