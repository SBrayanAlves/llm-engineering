# Plan

## Introdução

Plan mode existe para quando você quer que o Claude explore o contexto e proponha uma estratégia sem alterar os arquivos imediatamente.

## Conceitos fundamentais

O valor do modo de plano é reduzir o risco de começar a editar sem entender dependências, impactos e arquivos envolvidos. Ele é útil em tarefas amplas, refatorações, migrações e mudanças com alto acoplamento.

## Funcionamento interno

Em plan mode, o agente lê o projeto, monta hipóteses e descreve uma sequência de ação. A lógica é: entender primeiro, editar depois. Isso evita que mudanças sejam feitas cedo demais em um problema mal definido.

## Fluxo de funcionamento

1. Apresente o problema.
2. Peça um plano.
3. Revise dependências e riscos.
4. Aprove a execução apenas quando a direção estiver clara.

## Exemplo

```text
analyze the database schema and propose a migration plan
```

## Quando utilizar

- refatoração transversal;
- bugs com causa desconhecida;
- mudanças que atingem várias camadas;
- tarefas de arquitetura;
- migrações críticas.

## Quando não utilizar

- alterações triviais;
- correções simples e localizadas;
- tarefas em que o impacto já está totalmente claro.

## Boas práticas

- peça o plano antes de aceitar mudanças grandes;
- confirme arquivos, dependências e validações;
- use o plano como checklist de execução;
- mantenha o escopo pequeno quando possível.

## Resumo

Plan mode é o ponto de entrada certo quando você quer qualidade de decisão antes de velocidade de edição.
