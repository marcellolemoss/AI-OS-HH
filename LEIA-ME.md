# Pack AIOS: um AI Operating System para o Claude Code

Este pack monta um workspace do Claude Code igual ao que a gente usa na HH: estrutura de pastas, arquivos de contexto, skills de PowerPoint, Word e HTML no padrão da casa, handoff entre sessões, orquestração de agentes e meses de aprendizado técnico de Excel e Office. Você não precisa ler tudo. Quem lê e instala é o seu Claude.

## Três passos

1. **Descompacte** num caminho curto, fora do seu workspace atual: `C:\Pack-AIOS`.
2. **Abra o Claude Code** nessa pasta e cole:

```
Leia o INSTALAR.md inteiro e siga o roteiro. Antes de gravar qualquer coisa, me mostre o plano:
onde o workspace vai ficar e o que se mescla com o que eu já tenho.
```

3. **Reabra o Claude Code no workspace novo** e digite `/configurar-workspace`. Ele entrevista você e preenche tudo.

**Precisa de:** Windows, Claude Code (o app desktop é o melhor para nested sessions), Microsoft Office e Python 3.12. O `INSTALAR.md` confere.

## O que tem aqui

| Pasta | O que é | Para quem |
|---|---|---|
| `INSTALAR.md` | Roteiro de instalação | Seu Claude |
| `guias/01_arquivos-de-contexto.md` | Todos os arquivos de contexto, um a um: o que vai, o que não vai, quando carrega | Você e seu Claude |
| `guias/02_boas-praticas.md` | As 15 práticas que mais pesam e o que deu errado no caminho | Você |
| `guias/03_skills.md` | O que cada skill faz e do que depende | Você |
| `guias/settings/` | Settings de referência, explicados, e prompt para mesclar com os seus | Seu Claude |
| `workspace/` | O workspace pronto, que vira o seu | Instalação |
| `workspace/03. Sistema/Technical ref/` | Excel, Office rotulado, Word, PowerPoint, conversão, Windows, orquestração | Seu Claude, por gatilho |
| `referencia/` | Os arquivos reais do workspace de origem, limpos, e exemplos preenchidos | Consulta |

Comece a leitura por `guias/02_boas-praticas.md` e, para orquestração, por `workspace/03. Sistema/Technical ref/orquestracao.md`.

## Quatro avisos

- **Nada sobrescreve o que você já tem sem o seu ok.** Se você já tem workspace, o roteiro mescla.
- **A voz é sua.** O `voice-principles.md` vem com as regras gerais; as partes pessoais se preenchem com a extração.
- **As skills `docx`, `xlsx`, `pptx` e `pdf` são da Anthropic** e se instalam da fonte oficial, no roteiro.
- **Uso interno da HH.** As skills levam template e marca da casa. Para mandar a alguém de fora, fale antes com quem te passou o pack.
