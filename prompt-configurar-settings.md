# Prompt para configurar os settings

> Abra uma sessão do Claude Code na raiz do seu workspace, cole o texto do bloco abaixo e troque `<PASTA DO PACK>` pelo caminho onde você descompactou o pack.

```
Quero configurar meu Claude Code a partir de uma referência. Os arquivos estão em
<PASTA DO PACK>\guias\settings\: settings.json (referência do settings de usuário),
settings.local.json (referência do settings local do projeto) e settings-explicado.md
(o que cada chave faz e a recomendação).

Faça nesta ordem:
1. Leia o settings-explicado.md inteiro e os dois arquivos de referência.
2. Leia o que eu já tenho: C:\Users\<meu usuário>\.claude\settings.json e
   .claude\settings.local.json nesta pasta. Se não existirem, diga.
3. Monte a versão mesclada de cada um: mantenha tudo o que eu já tenho (permissões,
   plugins, variáveis); acrescente as chaves recomendadas que faltam; quando uma chave
   minha tiver valor diferente da recomendação, NÃO troque, só liste. Troque todo
   placeholder <...> pelo valor certo da minha máquina ou deixe a linha de fora, nunca
   grave placeholder. As regras de exemplo do settings.local.json só entram se eu
   confirmar que uso aquilo.
4. Me mostre, para cada arquivo, o diff entre o atual e o mesclado, e uma tabela curta:
   chave, valor atual, valor proposto, por quê. Pergunte numa só pergunta o que tiver
   conflito.
5. Só depois do meu ok: faça backup dos atuais (mesmo nome + .bak, na mesma pasta),
   grave os novos, valide que são JSON válidos e me diga o que muda a partir da
   próxima sessão (model e defaultMode só valem em sessão nova).

Não mexa em nada além desses dois arquivos.
```
