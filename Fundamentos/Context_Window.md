# Context Window

## O que e

A context window e a quantidade maxima de tokens que o modelo consegue considerar ao mesmo tempo. Ela inclui entrada, historico e parte da saida gerada durante a interacao.

## O que acontece na pratica

Quanto maior o contexto, mais informacao o modelo pode usar para responder. Quando o limite e pequeno, detalhes antigos podem sair da janela e deixar de influenciar a resposta.

## Quando isso afeta o resultado

- Conversas longas.
- Documentos grandes.
- Sistemas com muito historico.
- Prompts com instrucoes, exemplos e dados ao mesmo tempo.

## Como lidar melhor

- Resumir historicos longos.
- Guardar apenas o que importa.
- Separar tarefa, contexto e formato de saida.
- Recuperar informacao sob demanda em vez de enviar tudo sempre.

## Resumo rapido

A janela de contexto define o quanto o modelo consegue enxergar de uma vez. Se ela for mal usada, a qualidade cai mesmo com um modelo forte.
