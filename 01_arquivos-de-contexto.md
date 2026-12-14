# Arquivos de contexto

> Para o Claude de quem recebe o pack: este é o mapa completo dos arquivos que instruem o Claude neste desenho de workspace. Com ele dá para replicar a estrutura do zero ou consertar uma existente. Os modelos estão em `workspace/`; os arquivos reais de onde eles vieram, limpos, em `referencia/`.

## Cada arquivo guarda um tipo de conhecimento, e só um

O erro que derruba um workspace é misturar. Quando regra, fato, histórico e detalhe técnico moram no mesmo arquivo, ele cresce, o Claude lê tudo em toda sessão e passa a obedecer menos.

| Tipo de conhecimento | Pergunta-teste | Arquivo | Carrega quando |
|---|---|---|---|
| Quem é a pessoa | Vale em qualquer pasta? | `CLAUDE.md` global (`~/.claude/`) | Toda sessão, em qualquer pasta |
| Regra permanente | Tem "sempre", "nunca", "antes de X, faça Y"? | `CLAUDE.md` da raiz | Toda sessão no workspace |
| Regra de uma frente | Só vale neste cliente ou projeto? | `CLAUDE.md` da workstation | Quando um arquivo da pasta é lido ou editado, e pelo Routing Map |
| Fato que muda | É contato, status, decisão, gap? | `MEMORY.md` (raiz ou workstation) | No início de tarefa não trivial; o da workstation, pelo Routing Map |
| Decisão superada | Deixou de valer? | `CHANGELOG.md` | Só quando alguém pergunta o histórico |
| Como a pessoa escreve | É tom, palavra, formato de texto? | `voice-principles.md` | Antes de qualquer texto |
| Armadilha técnica | Só importa em certa tarefa? | `03. Sistema/Technical ref/<tema>.md` | Quando a tarefa toca o tema, pela tabela References |
| Manual de uma pasta | Explica o que tem ali e como refazer? | `README.md` da pasta | Antes de mexer na pasta |
| Procedimento repetível | É passo a passo com gatilho? | Skill | Pela descrição, ou por `/nome` |
| Estado de um trabalho | Serve só para a próxima sessão? | Handoff | Ao retomar |
| Configuração da ferramenta | Muda o comportamento do Claude Code? | `settings.json` | Toda sessão |

## A ordem de carregamento define o orçamento

```
toda sessão        ~/.claude/CLAUDE.md  →  CLAUDE.md da raiz  →  descrições das skills
tarefa não trivial MEMORY.md da raiz
assunto aparece    Routing Map  →  CLAUDE.md + MEMORY.md da workstation
tarefa específica  References   →  Technical ref, voice-principles, README da pasta
a pedido           CHANGELOG, handoff, outdated/
```

- **O que está na primeira linha é pago em toda conversa.** Corte sem dó: se a regra não muda comportamento toda semana, ela desce de nível.
- **Conflito se resolve pelo mais específico:** workstation vence raiz; raiz vence global. Um pedido na conversa vence os três.
- **Ponteiro em vez de cópia.** Um fato mora num lugar; os outros apontam. Cópia envelhece e vira contradição.
- **Para medir:** `/context` no Claude Code mostra o que carregou; a skill `revisao-contexto` conta tokens por arquivo e por cadeia de pastas.

---

## Ficha: `CLAUDE.md` global

- **Onde:** `C:\Users\<você>\.claude\CLAUDE.md`.
- **Guarda:** nome, papel, empresa, frentes atuais, o que a pessoa domina (para o Claude não explicar o básico), idioma, formato e profundidade de resposta, como entregar arquivo, regras de sessão em paralelo.
- **Não guarda:** estrutura de pastas, cliente, regra de um workspace.
- **Escreve:** a pessoa, com o `/configurar-workspace`.
- **Modelo:** `workspace/.claude/skills/configurar-workspace/templates/perfil-global.md`. **Real:** `referencia/global_CLAUDE.md`.
- **Erro comum:** colar o currículo. Só entra o que muda a resposta.

## Ficha: `CLAUDE.md` da raiz

- **Guarda, nesta ordem:** (1) onde estão `MEMORY.md` e `CHANGELOG.md`; (2) os quatro blocos e o teste de onde gravar; (3) regras de instrução e memória; (4) interação; (5) skills e segurança; (6) convenções; (7) Routing Map; (8) References.
- **Não guarda:** detalhe técnico, status, história, lista de arquivos de uma pasta, passo a passo.
- **Routing Map:** uma linha por workstation ou base de consulta. A coluna Trigger traz os nomes que aparecem na conversa (cliente, sigla, pessoa-chave, codinome).
- **References:** uma linha por arquivo condicional, no formato "Resource, Read when...". O gatilho diz a tarefa, não o assunto: "Gerar ou conferir `.xlsx`", não "Excel".
- **Formato da regra:** negrito com a regra em até dez palavras, depois o porquê ou a exceção em uma frase. Regra sem razão é desfeita na primeira vez que incomoda.
- **Modelo:** `workspace/CLAUDE.md`. **Real:** `referencia/raiz_AGENTS.md`.
- **Nome:** `CLAUDE.md`. No workspace de origem ele se chama `AGENTS.md`, com uma ponte `CLAUDE.md` de uma linha (`@AGENTS.md`), para o Codex ler o mesmo arquivo. Só use a ponte se você usa mais de uma ferramenta: com ela, o arquivo de subpasta deixa de carregar sozinho.

## Ficha: `CLAUDE.md` da workstation

- **Quatro seções, sempre nesta ordem:**
  1. **Identity:** o que é, que resultado entrega, o que rota para cá e o que **não** rota.
  2. **Resources:** tabela "Resource, Read when...", uma linha por recurso. Começa vazia.
  3. **Workflow:** passos da tarefa principal. Um passo ganha detalhe quando dá errado duas vezes.
  4. **Editorial Rules:** regras de escrita do domínio, em cima do voice principles.
- **Não guarda:** contatos e status (vão no `MEMORY.md` ao lado), manual de subpasta (README).
- **Escreve:** `/nova-workstation` cria; o Claude mantém.
- **Modelo:** `workspace/03. Sistema/Modelos/workstation/CLAUDE.md`. **Real:** `referencia/workstation-IA_AGENTS.md`.
- **Frente grande dentro da workstation** ganha o próprio par e uma linha em Resources da de cima.

## Ficha: `MEMORY.md`

- **Raiz:** decodificador de siglas, pessoas que aparecem em mais de uma frente, decisões estruturais, padrões observados sobre a pessoa. Nada de uma frente só.
- **Workstation:** Contacts, Projetos e status, Key Decisions (com data, quem e por quê), Gaps (o que falta e de quem depende).
- **Nunca entra:** log de sessão, número que vive num arquivo (aponte a planilha), decisão superada.
- **Escreve:** o Claude. Fato que a pessoa decidiu na sessão ele grava e lista no fim; regra que ele inferiu, pergunta antes.
- **Frase boa:** "**2026-10-10: relatório mensal passa a sair em PDF** (decisão de [Nome]). Razão: o sponsor não abria o deck." Data, decisão, dono, razão.
- **Frase ruim:** "Hoje trabalhamos no relatório e ficou bom."
- **Memória automática do Claude Code desligada** (`autoMemoryEnabled: false`): ela anota numa pasta escondida e compete com esta.
- **Modelos:** `workspace/MEMORY.md` e `workspace/03. Sistema/Modelos/workstation/MEMORY.md`. **Real:** `referencia/raiz_MEMORY.md`.

## Ficha: `CHANGELOG.md`

- **Onde:** ao lado do `MEMORY.md` cuja decisão mudou, ou do mais próximo acima.
- **Nasce** na primeira decisão superada, pelo molde. Nunca vazio.
- **Cada entrada:** data e mudança em uma frase; **Antes**; **Passou a**; **Por quê**. Mais recente no topo.
- **Leitura:** não por padrão. O Claude pergunta antes, ou lê quando alguém pede "por que mudamos X?".
- **Para que serve:** o `MEMORY.md` fica só com o que vale, sem perder a trilha, e ninguém reabre discussão encerrada.
- **Modelo:** `workspace/03. Sistema/Modelos/CHANGELOG.md`. **Real:** `referencia/raiz_CHANGELOG.md`.

## Ficha: `voice-principles.md`

- **Guarda:** tom, três registros (analítico, casual, e-mail), estilo de frase, palavras proibidas, padrões de memo e análise, formato, idiomas.
- **Nasce de extração, não de opinião:** o Claude lê cerca de 200 mensagens do Slack e 20 e-mails com texto de verdade e só registra padrão que se repete. O que é vício vai para "não replicar".
- **As editorial rules das workstations empilham em cima dele** e nunca o repetem.
- **Reextrair a cada três a seis meses.** O log das extrações fica no `CHANGELOG.md` da raiz.
- **Cuidado:** exemplos reais carregam nome de colega e cliente. No arquivo, só padrão e expressão curta.
- **Modelo:** `workspace/voice-principles.md`. **Real:** `referencia/raiz_voice-principles.md`, sem os registros casual e de e-mail, que são pessoais.

## Ficha: `README.md` de pasta

- **Quando criar:** pasta com regra própria, dado com pegadinha, processo para refazer ou mais de uma versão.
- **Guarda:** o que é, versão ativa, fonte e data de corte, como ler (colunas, unidades, filtros), como refazer (comando), o que foi conferido, limites.
- **Três tipos, com conteúdo diferente:**
  - **De análise:** pedido, definições que mudam o número, fontes, resultado, conferências, pendências.
  - **De base de dados:** linhas, período, dicionário de colunas, problemas conhecidos, quando atualizar.
  - **De código:** o que faz, como rodar, o que grava, limites.
- **Regra:** pasta com README, o Claude lê antes de mexer. O `CLAUDE.md` da workstation lista a pasta em Resources e não repete o conteúdo.
- **`Fontes/README.md`:** para cada arquivo copiado, origem, data, filtros e linhas. Fonte pesada fica onde está e só o registro entra.
- **Exemplo real:** `referencia/exemplo_README-de-pasta.md`.

## Ficha: Technical ref

- **Um arquivo por tema**, com linha na References da raiz. No workspace de origem, o arquivo único de 100 KB virou arquivos por tema porque qualquer tarefa de planilha carregava tudo.
- **Cada entrada:** sintoma, causa, o que resolveu, como pegar, data da verificação.
- **Entra** o que custou tempo e vai voltar a acontecer. **Não entra** regra de comportamento.
- **Modelo e conteúdo:** `workspace/03. Sistema/Technical ref/`.

## Ficha: skills, commands e agentes

- **Skill** (`.claude/skills/<nome>/SKILL.md`): procedimento com gatilho. A `description` é o que o Claude lê para decidir o disparo: o que faz, frases que acionam, quando **não** usar e para onde mandar.
- **Command** (`.claude/commands/<nome>.md`): atalho digitado. As skills HH usam um command que aponta para a pasta em `03. Sistema/Skills/Masters/`.
- **Agente** (`.claude/agents/<nome>.md`): papel fixo com modelo e ferramentas próprios, acionado por uma skill.
- **Descrição longa custa contexto em toda sessão.** Mantenha curta e distinta das vizinhas; o que sobra vai no corpo.
- **Pedido repetido três vezes vira skill.**

## Ficha: handoff

- **Onde:** `04. Bancada/Handovers/`, nome `Tema_handoff-assunto_aaaa-mm-dd.md`.
- **Duas camadas.** Camada 1 cabe numa tela: o que foi feito, ler antes, o que não se rediscute. Camada 2 é consulta: decisões com origem, leituras não confirmadas, armadilhas, o que ficou de fora por escolha.
- **Padrão é só contexto**, sem próximo passo e sem pergunta. Próximo passo só a pedido.
- **Memória não é handoff:** memória vale além da sessão, handoff é o estado de um trabalho. O handoff aponta para a memória e nunca grava nela.
- **Índice gerado por script**, 20 ativos, resto em `Backlog/`.
- **Exemplo preenchido (fictício):** `referencia/exemplo_handoff.md`.

## Ficha: settings

- **Usuário** (`~/.claude/settings.json`), **projeto** (`.claude/settings.json`) e **local** (`.claude/settings.local.json`). Cada chave explicada em `guias/settings/settings-explicado.md`.
- **As que mudam mais:** `autoMemoryEnabled: false`, `cleanupPeriodDays: 180`, `permissions.ask` com `Artifact`, `env.PYTHONUTF8`, `idleCompaction: false`.

---

## O teste de gravação, passo a passo

Quando surge algo que parece valer além da conversa:

1. **Vale além desta sessão?** Não: handoff ou nada.
2. **É regra ou fato?** Regra vai para `CLAUDE.md`; fato, para `MEMORY.md`.
3. **Vale em toda tarefa ou só em algumas?** Só em algumas: Technical ref, README da pasta ou skill.
4. **Vale em todas as frentes ou só nesta?** Só nesta: arquivo da workstation.
5. **Já está escrito em algum lugar?** Então corrija lá, não duplique.
6. **Substitui algo?** O texto antigo vai para o `CHANGELOG.md` com a razão.
7. **Quem decidiu?** A pessoa: grava e lista no fim. O Claude inferiu: pergunta antes.
8. **Muda fato citado em outros lugares?** Procure o termo antigo e corrija todos.

## Os sete sintomas de contexto doente, e o conserto

| Sintoma | Causa provável | Conserto |
|---|---|---|
| O Claude ignora uma regra | Arquivo longo, regra enterrada ou contradita | Cortar, subir a regra, procurar a contradição |
| Pergunta o que já foi decidido | Decisão ficou só na conversa | Gravar no `MEMORY.md` |
| Usa número velho | Número copiado para memória | Trocar por ponteiro |
| Não acha a pasta certa | Trigger pobre no Routing Map | Acrescentar nome, sigla, pessoa |
| Skill errada dispara | Descrições parecidas | Pôr "NÃO para X (skill Y)" nas duas |
| Refaz erro técnico | Ninguém registrou | Entrada na Technical ref no mesmo dia |
| Abre conversa já cheio | Muito carrega em toda sessão | `revisao-contexto`, onda de enxugar |
