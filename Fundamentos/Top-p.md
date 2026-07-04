# Top-p

## O que e

Top-p, ou nucleus sampling, escolhe palavras apenas dentro do conjunto minimo cuja probabilidade acumulada atinge o valor p. O modelo ignora tokens muito improvaveis fora desse nucleo.

## Intuicao simples

Em vez de considerar tudo, o modelo olha para as opcoes mais provaveis ate somar o suficiente para continuar gerando texto.

## Diferenca para temperature

- Temperature altera a distribuicao de probabilidades.
- Top-p corta a cauda de opcoes improvaveis.
- Os dois podem ser usados juntos.

## Quando faz sentido

- Criacao de texto com variedade controlada.
- Chatbots que precisam ser naturais, mas nao aleatorios demais.
- Casos em que voce quer limitar saidas muito improvaveis.

## Resumo rapido

Top-p controla diversidade filtrando as opcoes mais fracas. E util quando voce quer criatividade com mais estabilidade do que uma amostragem totalmente aberta.
