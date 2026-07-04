# Tokens

## O que sao

Tokens sao as unidades que um modelo de linguagem usa para ler e gerar texto. Um token pode ser uma palavra inteira, parte de uma palavra, um simbolo ou ate um espaco combinado com texto.

## Por que isso importa

- Custos de uso geralmente dependem da quantidade de tokens.
- O limite de contexto tambem e medido em tokens.
- Textos longos consomem mais memoria e deixam menos espaco para resposta.

## Exemplo simples

O texto "inteligencia artificial" pode virar varios tokens, enquanto "IA" pode virar apenas um ou dois, dependendo do tokenizer usado.

## Consequencias praticas

- Prompts mais longos podem ficar caros.
- Instrucoes repetidas desperdicam contexto.
- Respostas muito extensas tambem contam para o limite total.

## Boa pratica

Seja objetivo. Remova repeticoes, use marcadores claros e envie apenas o contexto necessario para a tarefa.
