# Context Limit

## O que e

O context limit e o teto maximo de tokens permitido por um modelo em uma interacao. Ele funciona como um orcamento total entre entrada e saida.

## Relacao com a context window

Em muitos materiais os dois termos aparecem juntos. A ideia pratica e simples: existe um limite real de quanto texto o modelo pode processar antes de truncar ou falhar.

## O que pode dar errado

- Parte do prompt pode ser cortada.
- O modelo pode esquecer instrucoes antigas.
- A resposta pode ficar incompleta.
- O custo pode subir rapido em fluxos longos.

## Estrategias para trabalhar dentro do limite

- Resumir entradas grandes.
- Remover dados redundantes.
- Fazer processamento em etapas.
- Dividir arquivos longos em blocos.
- Priorizar o que e necessario agora.

## Resumo rapido

O limite de contexto nao e um detalhe tecnico; ele define como voce organiza o problema para o modelo conseguir responder bem.
