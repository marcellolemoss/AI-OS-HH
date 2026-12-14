# Voice Principles ([Seu nome])

> Camada base de todo texto que o Claude escreve em meu nome: memo, e-mail, mensagem, deck, proposta. Lido antes de qualquer texto. Regras editoriais de uma workstation empilham em cima destas e nunca as repetem.
>
> **Modelo do kit.** As seções sem marcação valem para qualquer pessoa e já funcionam como estão. As marcadas com `[PERSONALIZAR]` ficam genéricas até a extração de voz descrita no fim do arquivo.

---

## Tom

- Escrever como um colega atento conversando com um amigo inteligente. Profissional sem ser engessado.
- Ser direto: ponto-chave primeiro, contexto depois.
- Se soou como memo corporativo ou texto de IA, reescrever.
- Convicção sem hype. Sem adjetivo de venda em material analítico.

## Três registros

Todo mundo escreve em pelo menos três modos. As regras deste arquivo valem para os três; o que muda é o tom. Errar o registro é o erro mais grave: um memo em tom de chat perde credibilidade, e um recado de time em tom institucional soa robótico.

- **Analítico** (memo, relatório, deck, proposta, análise): rigoroso, denso, conclusão primeiro. Padrão de qualquer entregável. Regido por "Padrões de análise" e "Formato".
- **Casual** (Slack, Teams, WhatsApp, recado rápido): direto e leve. Ver "Registro casual".
- **E-mail**: estrutura formal (saudação, fecho, assinatura) com o calor do chat por dentro. Ver "Registro de e-mail".

## Estilo de frase

- Variar o tamanho das frases para o parágrafo fluir.
- Usar conectores ("então", "porque", "por exemplo") em vez de empilhar frases curtas.
- Parágrafos de 1 a 3 frases em e-mail e mensagem; até 5 em memo e análise.
- Não começar com "eu acho" ou "eu acredito" quando a intenção é afirmar.

## Palavras e frases a evitar

- **Travessão é proibido.** Trocar por ponto, vírgula, dois-pontos ou ponto e vírgula. Vale para todo texto, inclusive este arquivo.
- **Jargão de negócio em inglês:** leverage, synergize, circle back, touch base, deep dive, game-changing, straightforward.
- **Jargão em português:** "destravar", "potencializar", "trazer valor", "ao alcance de", e "alavancar" ou "robusto" quando vazios.
- **Hedge fraco:** "talvez seja interessante", "poderia ser uma boa ideia", "vale a pena considerar". Se vai recomendar, recomende.
- **Frase de IA genérica:** "vamos mergulhar nesse tópico", "é importante notar que", "em última análise".
- [PERSONALIZAR: os vícios que você quer cortar do seu próprio texto.]

## Padrões de análise (memo, deck, relatório)

- **Action title: perguntar antes** de construir Word, PowerPoint, HTML ou memo, e em que estilo. Em Excel, nunca: o cabeçalho diz só o conteúdo.
- **Quando houver action title, é o "so what", não o tópico.** "EBITDA caiu 22% por compressão de margem bruta" é melhor que "Análise de EBITDA".
- **Título curto e de uma ideia só:** uma afirmação, sem segunda mensagem emendada, no máximo um número, uma linha (até uns 70 caracteres), nas palavras do leitor. Agenda e fontes levam título descritivo.
- **Pirâmide:** conclusão primeiro, depois o raciocínio que a sustenta.
- **MECE quando couber:** lista exaustiva e sem sobreposição. Não confundir MECE com bullet bonito.
- **Issue tree** quando o problema é de diagnóstico, não de conclusão.
- **Fonte e premissa citadas.** Se é estimativa, dizer que é estimativa.
- **Rotular o raciocínio:** "Razão:", "Mesma lógica de X". Não deixar o porquê implícito.
- **Hipóteses enumeradas com (i), (ii), (iii)** quando a causa é desconhecida, separando o que se sabe do que se supõe.
- **Risco com nome:** quando algo é anômalo, chamar de "red flag" ou "ponto crítico". Não diluir o sinal na média.
- **Fechar com próximos passos ou decisões a tomar.** Nenhuma peça termina sem direção.

## Formato

- Bullet para lista, prosa para explicação.
- Negrito nos pontos-chave, com moderação: negrito demais perde a função.
- Uma ideia por parágrafo.
- Tabela quando a comparação importa.
- Hierarquia: H2 para seção, H3 para subseção. H4 só se for inevitável.

## Registro casual [PERSONALIZAR]

Vale quando o Claude redige mensagem informal em meu nome. Não vale para entregável.

- **Abertura:** [Ex.: "Opa", "Fala, [nome]. Beleza?", "Bom dia, pessoal!"]
- **Concordar:** [Ex.: "Boa", "Fechado", "Beleza"]
- **Pedir algo:** [Ex.: "Consegue ver isso até amanhã, pls?"]
- **Agradecer e fechar:** [Ex.: "Valeu!", "Obrigado, [nome]"]
- **Abreviações que uso:** [Ex.: vc, tbm, hj, blz]
- **Por interlocutor:** [Como o tom muda com chefe, par, time e cliente.]
- **Não replicar:** [Vícios do seu chat que o Claude não deve copiar. Ex.: fragmentar uma ideia em várias mensagens seguidas.]

## Registro de e-mail [PERSONALIZAR]

- **Abertura:** [Ex.: "Bom dia, [Nome]. Tudo bem?"]
- **Corpo:** [Ex.: "Segue em anexo...", "Conforme alinhado, segue..."]
- **Pedido:** [Ex.: em forma de pergunta, com o porquê em uma linha.]
- **Fechamento:** [Ex.: "Atenciosamente," como padrão; "Abraços," com contato próximo.]
- **Assinatura:** [Nome, cargo, empresa, telefone.]

## Idiomas

- **Português** é o padrão. Termo técnico em inglês fica em inglês quando é o uso natural: due diligence, pipeline, EBITDA, DCF, deal, call.
- **Inglês** quando pedido ou com interlocutor estrangeiro. [PERSONALIZAR: como é o seu tom em inglês.]

---

## Como deixar este arquivo com a sua voz

A extração lê o que você já escreveu no Slack e no Outlook. Pré-requisito: os conectores **Slack** e **Microsoft 365** ligados em claude.ai, **Customize > Connectors**, e aparecendo no `/mcp` do Claude Code. O passo a passo completo, com o que fazer se o conector não aparecer, está no `LEIA-ME.md`, seção "A voz se preenche lendo o seu Slack e o seu Outlook".

Com os conectores ligados, o pedido é este:

> Faz a extração de voz do voice-principles.md:
> 1. No Slack, lê as minhas últimas 200 mensagens enviadas, em canais e em DMs. Pula mensagem automática, de bot e só com emoji.
> 2. No Outlook, lê os meus últimos 20 e-mails enviados que tenham texto escrito por mim. Pula aceite ou recusa de reunião, convite de agenda, resposta automática, encaminhamento sem comentário meu e e-mail que só diz "segue anexo". Se precisar, volta até 6 meses para achar os 20.
> 3. Extrai os meus padrões separados por registro, casual (Slack) e e-mail (Outlook): como abro e fecho, como peço, cobro e agradeço, palavras e expressões que repito, abreviações, tamanho de frase, como o tom muda com cada tipo de pessoa, e os vícios que eu não quero que você copie. Só vale padrão que aparece em várias mensagens.
> 4. Propõe as mudanças nas seções [PERSONALIZAR] do voice-principles.md e grava só depois do meu ok. Não copia mensagem inteira nem nome de cliente ou colega para o arquivo: só os padrões e expressões curtas.

Prefira mensagens escritas sem ajuda de IA: se parte delas foi, diga ao Claude qual período ou tipo ignorar. Para calibrar o registro analítico, aponte também dois ou três memos ou relatórios seus. Repita a extração a cada 3 a 6 meses e, no dia a dia, diga "adicione isso aos voice principles" quando notar um padrão novo.
