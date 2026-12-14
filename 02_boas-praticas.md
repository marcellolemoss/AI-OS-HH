# Boas práticas do AIOS

> As práticas que mais pesam no resultado, em ordem de impacto, e onde cada uma está implementada no pack.

## 1. Cada tipo de material tem uma skill, com template e código

O Claude não monta Excel, Word, PowerPoint ou HTML no improviso. A skill diz o passo a passo e traz o script que gera o arquivo; a identidade visual mora no template e no código, e o Claude escolhe blocos, não cores. Em `workspace/03. Sistema/Skills/Masters/`.

## 2. A peça se pensa antes de se montar

Quem lê, que decisão a peça pede, a história contada só pelos títulos. Só depois o arquivo. Documento ruim quase sempre é conteúdo mal estruturado. Na `ppt-thinking-partner` e em `workspace/03. Sistema/Technical ref/montagem-de-documentos.md`.

## 3. Título é decisão, e o Claude pergunta antes

Action title afirma a conclusão, tem uma ideia e cabe numa linha; título descritivo diz o conteúdo. O Claude pergunta qual usar em Word, PowerPoint, HTML e memo. Em Excel nunca há action title.

## 4. Voz extraída, não descrita

O `voice-principles.md` nasce da leitura de mensagens reais e é lido antes de qualquer texto. A lista do que evitar é o que mais muda o resultado.

## 5. O Claude olha o que gerou antes de entregar

Validar o arquivo, renderizar em imagem, abrir a imagem, passar o checklist. Texto cortado e tabela estourada só aparecem olhando. Em gráfico, o render que vale é o do PowerPoint.

## 6. Todo número tem fonte, e a fonte vai junto

`Fontes/` ao lado do entregável, cópia renomeada, origem registrada. Número em Excel é fórmula sobre a base. Estimativa leva tag.

## 7. "Pronto" é um número que bate

Toda tarefa delegada tem um número de controle. Se não bate, para e reporta, nunca ajusta a regra até bater. O relato separa o que foi conferido do que só foi dito.

## 8. Instrução em camadas

Regra, fato, condicional, histórico e estado em arquivos diferentes. Detalhe em `01_arquivos-de-contexto.md`.

## 9. Erro vira registro no mesmo dia

Armadilha técnica vai para a Technical ref; preferência, para o `CLAUDE.md` ou o voice. É por isso que a Technical ref resolve tanto problema: cada linha já foi um erro real.

## 10. O arquivo editado pela pessoa é a fonte

Antes de regerar, o Claude lê a versão editada. Ela vira a oficial, a anterior vai para `outdated/`, e nenhuma edição manual some.

## 11. Pergunta só quando muda o resultado

Unidade de corte, regra de data, público e etapa são perguntas. Pasta, nome e formato seguem o padrão e são avisados no fim.

## 12. Uma linha de trabalho por sessão, e handoff entre elas

Trabalho longo atravessa conversas: `/handoff`, conversa limpa, `/retomar`. Ao reaproveitar uma sessão filha, o limite é 35% da janela de contexto.

## 13. Delegar com contrato

Sessão ou subagente recebe brief fechado, escreve só no que é dele, e um único integrador junta. Em `workspace/03. Sistema/Technical ref/orquestracao.md`.

## 14. Código de terceiro passa por inspeção

Skill, plugin, MCP ou repositório: a `skill-inspector` lê a fonte antes de instalar. Vale também para este pack.

## 15. Revisão periódica do que instrui o Claude

De tempos em tempos, `/revisao-contexto`: audita os arquivos, cruza com as conversas reais e corrige por ondas. Toda mudança estrutural roda `checar-workspace`.

## O que deu errado no caminho, e a regra que ficou

| O que aconteceu | Regra |
|---|---|
| Arquivo técnico único de 100 KB carregava inteiro em qualquer planilha | Um arquivo por tema, por gatilho |
| `AGENTS.md` da raiz com 30 KB; a maior frente abria lendo 160 KB | Mapa e regra na raiz; o resto desce |
| Regra de "publicar sempre como artifact" gerava pergunta em toda peça | Só quando a pessoa pede |
| Regra nova propagada a quatro relatórios e depois revertida | Testar num caso e confirmar antes de espalhar |
| Duas sessões no mesmo Chrome mudaram o filtro uma da outra | Aba própria, ou em série |
| Processo Python encerrado por nome matou o de outra sessão | Encerrar só pelo PID próprio |
| `grep` em pasta só-nuvem baixou cerca de 1 GB | Fora do workspace só com ok; ler atributo antes |
| Entregável salvo pelo Excel por script nasceu criptografado | Gerar por openpyxl; por COM, fechar sem salvar |
