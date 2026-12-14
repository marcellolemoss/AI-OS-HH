# AI Operating System: o seu workspace do Claude Code, pronto para usar

Esta pasta é um workspace já organizado para o Claude Code. Ela traz a estrutura de pastas, os arquivos de contexto que o Claude lê em toda sessão e as skills de rotina. Depois de um setup de uns 20 minutos, o Claude abre cada conversa sabendo quem você é, onde fica cada trabalho, onde gravar cada coisa e como você escreve.

A ideia central é separar o contexto por tipo. Regra que vale sempre fica num arquivo curto que o Claude lê em toda sessão. Fato que muda fica em memória. Conhecimento técnico que só importa em certas tarefas fica em arquivos por tema, lidos só quando a tarefa pede. Histórico de decisão fica fora do contexto. E o estado de um trabalho em andamento fica num handoff. Assim cada sessão carrega só o que precisa, e tudo o que o Claude sabe sobre você está em arquivos que você consegue abrir e corrigir.

## Comece por aqui: três passos deixam o workspace funcionando

**Antes, se puder:** conecte o Slack e o Microsoft 365 na sua conta do Claude (passo 1 da seção "A voz se preenche lendo o seu Slack e o seu Outlook", mais abaixo). Com os dois conectados, o setup já faz a extração da sua voz na mesma conversa.

1. **Coloque esta pasta num lugar com backup**, como OneDrive ou Google Drive. Pode renomear. Só não a coloque dentro de outro projeto do Claude Code.
2. **Abra o Claude Code nesta pasta.** No app desktop, aba Code, escolha a pasta. No VS Code, abra a pasta (File, Open Folder) e depois o painel do Claude. No terminal, entre na pasta e rode `claude`. Na primeira vez, confirme que confia na pasta.
3. **Digite `/configurar-workspace`.** O Claude entrevista você, preenche os arquivos e cria as primeiras workstations. No fim, ele pede para você reiniciar a sessão, porque o `CLAUDE.md` novo só vale numa sessão nova.

Se você recebeu skills em zip junto com esta pasta, o setup oferece instalar. Dá para fazer depois também: abra o Claude Code aqui e peça "instala as skills seguindo o INSTALAR.md", com o caminho da pasta onde estão os zips.

**Requisito:** Claude Code instalado e logado com a sua conta do claude.ai. As quatro skills de rotina abaixo não precisam de Python nem de nada além disso. O `/handoff` traz dois scripts que conferem os caminhos e mantêm o índice: com Python instalado, ele os usa; sem Python, faz a mesma conferência à mão. Algumas skills que você instalar depois podem precisar de Python, e a instalação avisa. Para a extração de voz, os conectores do Slack e do Microsoft 365.

## O que vem na pasta

```
AI Operating System/
├── LEIA-ME.md                  este guia
├── CLAUDE.md                   regras e mapa, lido em toda sessão
├── MEMORY.md                   fatos que valem para mais de uma frente
├── voice-principles.md         como você escreve
├── .claude/
│   ├── settings.json           desliga a memória automática do Claude Code
│   └── skills/                 uma pasta por skill
│       └── ...                 configurar-workspace, nova-workstation, handoff, retomar e outras
├── 01. Workstations/           um cliente, projeto ou frente por pasta
├── 02. Knowledge base/         o que você consulta
├── 03. Sistema/
│   ├── Modelos/                molde de workstation e de CHANGELOG
│   ├── Skills/Masters/         skills de PowerPoint, Word e HTML da HH
│   ├── Dev/                    scraping, checagem de estrutura, mods
│   └── Technical ref/          armadilhas técnicas, um arquivo por tema
└── 04. Bancada/
    ├── WIP/                    o que está sendo construído
    ├── Temp/                   apoio descartável
    └── Handovers/              passagem de bastão entre sessões
```

A pasta `.claude/` pode aparecer escondida no Mac. No Windows, aparece normal.

## A estrutura tem quatro blocos, e cada um responde uma pergunta

| Bloco | Pergunta | O que mora lá |
|---|---|---|
| `01. Workstations/` | Onde está o trabalho? | Uma pasta por cliente, projeto ou frente com dono e resultado |
| `02. Knowledge base/` | O que eu consulto? | Pesquisas, bases de dados, templates, documentação, referências externas |
| `03. Sistema/` | Como o Claude trabalha? | Modelos, referência técnica, scripts de apoio |
| `04. Bancada/` | O que está em andamento? | `WIP/`, `Temp/` e `Handovers/`. Nada mora aqui |

**Onde gravar algo novo se decide por quatro perguntas, na ordem.** A primeira resposta "sim" define o destino:

1. Tem dono e resultado (cliente, projeto, frente)? Vai para `01. Workstations/<nome>/`.
2. Está em andamento ou é descartável? Vai para `04. Bancada/`.
3. Faz o Claude funcionar? Vai para `03. Sistema/`.
4. Serve de consulta para os anteriores? Vai para `02. Knowledge base/`.

Três regras mantêm a estrutura estável:
- **Pasta não muda de lugar quando o status muda.** Projeto encerrado fica onde está; o status vive no `MEMORY.md`.
- **Item do `WIP/` sai em até 30 dias**, para o destino ou para o `Temp/`.
- **Pasta vazia com nome certo não se apaga.** Ela sinaliza um gap: algo que devia existir e ainda não existe.

## Cada arquivo de contexto guarda um tipo de conhecimento, e só um

| Arquivo | Guarda | Quando o Claude lê | Quem escreve |
|---|---|---|---|
| `CLAUDE.md` global (na pasta do usuário) | Quem você é, seu papel, como gosta de receber resposta | Em toda sessão, em qualquer pasta | O setup, com você |
| `CLAUDE.md` da raiz | Regras do workspace, Routing Map, índice de referências | Em toda sessão aberta nesta pasta | O Claude, só com seu ok |
| `CLAUDE.md` da workstation | Regras daquele cliente ou projeto | Quando a tarefa toca aquela pasta | O Claude, só com seu ok |
| `MEMORY.md` | Fatos que mudam: pessoas, status, decisões em vigor, gaps | No início de tarefa que não é trivial | O Claude, só com seu ok |
| `CHANGELOG.md` | Decisões superadas e o porquê | Só quando você pede o histórico | O Claude, quando uma decisão muda |
| `voice-principles.md` | Como você escreve | Antes de qualquer texto | Extração dos seus textos, depois ajustes |
| `03. Sistema/Technical ref/<tema>.md` | Armadilhas técnicas já resolvidas | Só quando a tarefa toca o tema | O Claude, quando algo custou tempo |
| `README.md` de pasta | O manual local daquela pasta | Antes de mexer na pasta | O Claude, quando a pasta ganha regra própria |
| Handoff | O estado de um trabalho que continua noutra sessão | Ao retomar aquele trabalho | A skill `/handoff` |

**Antes de gravar qualquer aprendizado, o Claude aplica um teste.** Se é regra ("sempre", "nunca", "antes de X, faça Y"), vai para o `CLAUDE.md`. Se é fato que pode mudar, vai para o `MEMORY.md`. Se só vale em certa tarefa, vai para a `Technical ref/` ou para o README da pasta, nunca para o `CLAUDE.md`. Se é decisão que foi substituída, vai para o `CHANGELOG.md`. O arquivo da workstation vence o da raiz.

## O CLAUDE.md tem três níveis, e todos são curtos e prescritivos

**O global** fica na sua pasta de usuário (`C:\Users\<você>\.claude\CLAUDE.md` no Windows, `~/.claude/CLAUDE.md` no Mac) e vale para qualquer pasta em que você abrir o Claude Code. Diz quem você é, sua função, os assuntos em que você é especialista (para o Claude calibrar a profundidade), idioma, tom e formato de resposta. O setup cria ou complementa esse arquivo, sempre com sua confirmação.

**O da raiz** é o coração do workspace. Traz as regras de estrutura, de memória, de interação, de skills e de convenção, e fecha com duas tabelas que funcionam como índice:
- **Routing Map:** liga um assunto a uma pasta. "Apareceu o Cliente A, ler o `CLAUDE.md` e o `MEMORY.md` de `01. Workstations/Cliente A/` antes de responder."
- **References:** liga uma tarefa a um arquivo condicional, no formato "Resource, Read when...". "Montar modelo financeiro, ler `03. Sistema/Technical ref/excel.md`."

**O de cada workstation** tem quatro seções, sempre nesta ordem: **Identity** (o que é, o que rota para cá e o que não rota), **Resources** (uma linha por recurso da pasta, com o gatilho de leitura), **Workflow** (passos da tarefa principal) e **Editorial Rules** (regras de escrita daquele domínio, em cima do voice principles). O Claude Code carrega esse arquivo sozinho quando lê ou edita algo da pasta, e o Routing Map garante a leitura quando o assunto aparece na conversa.

**Cada linha de `CLAUDE.md` custa contexto em toda sessão.** Por isso ele é mapa, roteamento e regra, uma linha por recurso. O detalhe mora no README da pasta ou no `MEMORY.md`. Quando o Claude errar a mesma coisa duas vezes, aí sim vale uma regra nova.

## O MEMORY.md guarda o que é verdade hoje, e cada nível tem o seu

O da raiz guarda só o que atravessa workstations: um decodificador de siglas e nomes internos, as pessoas que aparecem em mais de uma frente, um ponteiro com status de uma linha para cada cliente ou projeto, as decisões estruturais do workspace e padrões observados sobre você (por exemplo, "dito por voz, então palavra técnica pode chegar errada").

O de cada workstation tem quatro seções: **Contacts** (quem é quem e o que saber para trabalhar com cada pessoa), **Projetos e status**, **Key Decisions** (o que está decidido, com data e razão) e **Gaps** (o que falta saber, e de quem depende).

Três coisas nunca entram em memória:
- **Log de sessão.** "Hoje fizemos X" é handoff, não memória.
- **Número que vive num arquivo.** A memória aponta para a planilha; o valor copiado envelhece.
- **Decisão superada.** Vai para o `CHANGELOG.md`.

**Você não escreve memória à mão.** Diga "lembra disso: ..." e o Claude grava no arquivo certo e lista no fim. Ele só pergunta antes quando a regra foi inferida por ele. A memória automática do Claude Code fica desligada no `.claude/settings.json`, porque memória que você não vê não dá para auditar e compete com a que está nos arquivos.

## O CHANGELOG.md guarda o porquê sem pesar no contexto

Quando uma decisão registrada no `MEMORY.md` muda, o estado anterior e a razão da troca vão para um `CHANGELOG.md` ao lado daquele `MEMORY.md`. Ele nasce na primeira vez que for preciso, a partir do molde em `03. Sistema/Modelos/`. O Claude não lê o `CHANGELOG.md` por padrão; lê quando você pergunta "por que mudamos X?". Assim o `MEMORY.md` fica limpo e atual, sem perder a trilha.

## O voice-principles.md faz o Claude escrever como você

É lido antes de qualquer texto: e-mail, mensagem, memo, deck, proposta. Já vem com regras que valem para qualquer pessoa (ponto-chave primeiro, sem travessão, sem jargão vazio, sem frase típica de IA, action title em material analítico) e com seções marcadas `[PERSONALIZAR]`, que ficam genéricas até você rodar a extração de voz.

**A extração é o passo que mais muda a qualidade do texto.** O passo a passo está na seção seguinte. As regras editoriais de cada workstation empilham em cima do voice principles e nunca repetem o que já está nele.

## A voz se preenche lendo o seu Slack e o seu Outlook

O Claude lê o que você já escreveu: as suas últimas 200 mensagens no Slack, que mostram o registro casual, e os seus últimos 20 e-mails com texto de verdade, que mostram o registro de e-mail. Daí ele extrai os seus padrões e propõe o preenchimento das seções `[PERSONALIZAR]`. Leva uns 15 minutos.

### Passo 1: conectar o Slack e o Microsoft 365 na sua conta do Claude

1. Abra o claude.ai e vá em **Customize > Connectors**.
2. Em **Slack**, clique em **Connect** e entre com a sua conta de trabalho.
3. Em **Microsoft 365**, que é o conector que dá acesso ao Outlook, clique em **Connect** e entre com o seu e-mail de trabalho.
4. **Se um dos dois não aparecer ou pedir aprovação de administrador**, fale com quem administra a conta Claude da empresa ou com o TI. Em planos Team e Enterprise, o administrador libera o conector para a organização antes, e o Microsoft 365 precisa de um consentimento único do administrador do Microsoft da empresa. Conta pessoal do Outlook (outlook.com, hotmail) não conecta.

### Passo 2: conferir que o Claude Code enxerga os conectores

1. Feche e abra o Claude Code, logado com a mesma conta do claude.ai. Os conectores só aparecem com login de assinatura, não com chave de API.
2. Digite `/mcp`. A lista deve trazer `claude.ai Slack` e `claude.ai Microsoft 365`. Se um deles estiver escondido em "Show unused connectors", abra e conecte por ali.

### Passo 3: pedir a extração

Se você está rodando o `/configurar-workspace`, escolha "fazer a extração agora" quando ele perguntar. Fora do setup, cole este pedido no Claude Code, aberto no workspace:

```
Faz a extração de voz do voice-principles.md:
1. No Slack, lê as minhas últimas 200 mensagens enviadas, em canais e em DMs. Pula mensagem automática, de bot e só com emoji.
2. No Outlook, lê os meus últimos 20 e-mails enviados que tenham texto escrito por mim. Pula aceite ou recusa de reunião, convite de agenda, resposta automática, encaminhamento sem comentário meu e e-mail que só diz "segue anexo". Se precisar, volta até 6 meses para achar os 20.
3. Extrai os meus padrões separados por registro, casual (Slack) e e-mail (Outlook): como abro e fecho, como peço, cobro e agradeço, palavras e expressões que repito, abreviações, tamanho de frase, como o tom muda com cada tipo de pessoa, e os vícios que eu não quero que você copie. Só vale padrão que aparece em várias mensagens.
4. Propõe as mudanças nas seções [PERSONALIZAR] do voice-principles.md e grava só depois do meu ok. Não copia mensagem inteira nem nome de cliente ou colega para o arquivo: só os padrões e expressões curtas.
```

Se parte das suas mensagens ou e-mails foi escrita com ajuda de IA, diga ao Claude qual período ou qual tipo ignorar. Senão, ele aprende a voz da IA e não a sua.

### Passo 4: revisar e testar

- **Leia a proposta antes de aprovar.** Corte o que não é seu e decida o que é estilo e o que é vício. Vício vai para "não replicar".
- **Teste na hora:** peça "escreve uma mensagem de Slack para o time cobrando o relatório de sexta" e "escreve um e-mail para um cliente mandando a proposta revisada". Se não soar como você, diga o que destoou e peça para ajustar o voice principles.
- **Material analítico (opcional):** para calibrar memo, relatório e deck, aponte dois ou três documentos que você escreveu e peça "usa estes para ajustar o registro analítico do voice principles".
- **Mantenha vivo:** refaça a extração a cada três a seis meses. No dia a dia, quando notar um padrão novo, diga "adiciona isso aos voice principles".

## A Technical ref guarda o que só importa em certas tarefas

`03. Sistema/Technical ref/` é a memória técnica do workspace: armadilhas que custaram tempo e vão voltar a acontecer, um arquivo por tema (planilhas, PDFs, um sistema da empresa, uma API). Cada entrada tem sintoma, causa, o que resolveu e a data.

Nenhum arquivo dali carrega por padrão. Quando nasce um tema novo, ele ganha uma linha na tabela de References do `CLAUDE.md` da raiz, com o gatilho de leitura. Para registrar, diga "anota essa armadilha na Technical ref". O `README.md` da pasta traz o formato.

## O README de cada pasta é o manual local

Toda pasta que tem regra própria, dado com pegadinha ou processo para refazer ganha um `README.md`: o que tem ali, qual é a versão ativa, como ler os dados, de onde vieram. A regra é simples: pasta com README, o Claude lê o README antes de mexer. O `CLAUDE.md` da workstation lista essas pastas em Resources e não repete o conteúdo.

## As skills fazem o trabalho repetível

Skill é um procedimento empacotado: uma pasta com um `SKILL.md` (instruções) e, às vezes, scripts e referências. Mora em `.claude/skills/<nome>/`; as cinco da HH moram em `03. Sistema/Skills/Masters/`. O Claude escolhe a skill sozinho pela descrição dela, ou você chama digitando `/nome`.

As de rotina são estas (a lista completa está em `03_skills.md`, nos guias do pack):

| Skill | O que faz | Quando usar |
|---|---|---|
| `/configurar-workspace` | Entrevista você e preenche o workspace | Uma vez, no começo. Pode rodar de novo para refazer uma parte |
| `/nova-workstation` | Cria a pasta de um cliente ou projeto pelo molde, preenche com você e põe a linha no Routing Map | Todo cliente, projeto ou frente nova |
| `/handoff` | Registra onde o trabalho parou, o que está decidido e o que pode dar errado; o próximo passo entra quando você pede | Quando um trabalho vai continuar noutra sessão |
| `/retomar` | Abre a sessão a partir de um handoff, confere o que mudou e devolve o fio antes de agir | No começo da sessão seguinte |

**Skill nova passa por uma leitura antes de instalar**, mesmo vinda de colega: o Claude lê o `SKILL.md` e os scripts, diz o que ela faz, o que instala e o que acessa, e só instala com seu ok. **Pedido que se repete vira skill:** quando você colar as mesmas instruções pela terceira vez, o Claude sugere transformar em skill.

## Handoff e retomada: memória não é handoff

A janela de contexto acaba, e trabalho longo atravessa sessões. `/handoff` grava em `04. Bancada/Handovers/` um arquivo em duas camadas. A **camada 1** cabe numa tela e basta para a sessão nova se situar: o que foi feito, o que ler antes, o que não se rediscute e onde pôr a mão. A **camada 2** guarda o resto para consulta: decisões com origem, leituras do Claude que você não confirmou, armadilhas, o que ficou de fora por escolha.

Por padrão o handoff é só contexto: grava sem fazer pergunta e responde só com a linha `/retomar <nome>`, pronta para colar na sessão nova. Se você quer deixar a próxima tarefa engatilhada, peça "faz o handoff com próximo passo": aí ele escreve o próximo passo com critério de pronto e confirma com você antes de gravar. Antes de gravar, confere que todo caminho citado existe; depois, atualiza o índice em `04. Bancada/Handovers/README.md`, que mantém os 20 mais recentes e move os antigos para `Backlog/`.

`/retomar` abre a sessão seguinte: lê só a camada 1 e os arquivos indicados, confere o que mudou na pasta desde então e devolve o fio numa tela antes de agir. Se o handoff tem próximo passo e nada mudou, segue com ele; se algo mudou, pergunta; se não tem, espera a sua instrução. Divergência entre o handoff e a pasta é reportada, nunca consertada por conta própria.

A divisão é fixa: memória guarda o que vale além de uma sessão; handoff guarda o estado de um trabalho. O handoff aponta para a memória e nunca grava nela.

## O dia a dia em doze frases

| Você diz | O que acontece |
|---|---|
| "cria uma workstation para o Cliente A" | `/nova-workstation`: pasta, `CLAUDE.md`, `MEMORY.md` e linha no Routing Map |
| "lembra disso: ..." | O Claude grava no arquivo certo e lista no fim o que gravou |
| "joguei o arquivo" | Procura pelos mais recentes na sua pasta de Downloads |
| "tirei um print" | Procura pelos mais recentes na sua pasta de capturas de tela, abre antes de usar |
| "escreve um e-mail para ..." | Lê o `voice-principles.md` antes e salva no destino, se for arquivo |
| "/handoff" | Grava o estado do trabalho para outra sessão |
| "/retomar" | Oferece os handoffs mais recentes e retoma o escolhido |
| "por que mudamos X?" | Lê o `CHANGELOG.md` da pasta |
| "adiciona isso aos voice principles" | Propõe a regra nova no arquivo de voz |
| "anota essa armadilha na Technical ref" | Registra no arquivo do tema e põe a linha em References, se o tema for novo |
| "instala essa skill" | Lê a fonte, explica o que faz e instala só com seu ok |
| "isso está organizado direito?" | Confere a estrutura contra as regras do `CLAUDE.md` e aponta o que está fora do lugar |

## As convenções que valem em toda sessão

- **Toda análise carrega as fontes numa pasta `Fontes/`** ao lado do entregável: cópia, nunca o original movido, renomeada e com a origem registrada. Fonte da web vira arquivo com URL e data.
- **Só a versão ativa fica na raiz da pasta**; as anteriores vão para `outdated/`. Documento vivo não leva data no nome.
- **Nome de arquivo:** `Tema_nome-do-arquivo_aaaa-mm-dd`. **Nome de pasta:** só a primeira letra maiúscula, com número quando a ordem de leitura importa.
- **Pergunta só quando a resposta muda o resultado e não há padrão** (unidade de corte, regra de data, público). Destino, formato e nome seguem o padrão e são avisados no fim.
- **Entregável vai para o destino sem pergunta.** Bancada só a pedido ou em rascunho.
- **Fora do workspace:** o Claude só lê pasta de fora com seu ok, e dado de cliente não sai do workspace (link público, upload, conector) sem seu ok.

## A manutenção leva minutos, se for feita com frequência

- **Toda semana:** feche com `/handoff` o que vai continuar. Limpe o `04. Bancada/Temp/` quando quiser.
- **Todo mês:** peça "confere o workspace": item no `WIP/` com mais de 30 dias, workstation sem `CLAUDE.md` ou `MEMORY.md`, workstation fora do Routing Map, caminho citado que não existe mais.
- **A cada três a seis meses:** refaça a extração de voz e releia o `CLAUDE.md` da raiz cortando o que não vale mais sempre. O comando `/doctor` do Claude Code também sugere o que podar.
- **Quando o Claude errar a mesma coisa duas vezes:** peça para virar regra no `CLAUDE.md` ou armadilha na `Technical ref/`.

## Seis princípios sustentam o desenho

- **Um tipo de conhecimento por arquivo.** Regra, fato, condicional, histórico e estado não se misturam. Ponteiro em vez de cópia.
- **Contexto é orçamento.** O que vale sempre é curto e carrega sempre; o resto entra por gatilho.
- **Tudo visível.** A memória está em arquivo que você abre e corrige, nunca escondida na ferramenta.
- **O que você decidiu ou mandou registrar, o Claude grava e lista.** Regra que ele inferiu só entra com seu ok.
- **Erro real vira regra.** Cada regra e cada armadilha nasce de um problema que aconteceu, com data.
- **A estrutura se confere de tempos em tempos.** O que degrada em silêncio (caminho quebrado, pasta esquecida, workstation sem memória) só aparece quando alguém procura.
