# Costs

## Introducao

Custos na API da Anthropic dependem de quanto contexto voce envia, quanto o modelo gera e quais recursos adicionais voce aciona. Em sistemas reais, custo e parte da arquitetura, nao apenas do financeiro.

## Conceitos fundamentais

Os principais vetores de custo sao:

- tokens de entrada;
- tokens de saida;
- tool use;
- prompt caching;
- streaming;
- structured outputs.

## Funcionamento interno

O billing da API observa o prompt, a resposta e os recursos ativados. Em prompt caching, parte dos tokens pode virar cache read ou cache write. Em tool use, ha tokens adicionais na definicao das ferramentas e nos blocos de tool use/tool result.

## Como estimar custo

| Fator | Impacto |
|---|---|
| prompt longo | aumenta input tokens |
| resposta longa | aumenta output tokens |
| tool schemas grandes | aumentam input tokens |
| cache hit | reduz custo de reprocessamento |
| streaming | nao muda o modelo de custo, mas pode ajudar em latencia |

## Exemplo prático

Um backend que envia o mesmo system prompt em toda requisicao tende a gastar mais do que um backend com prompt caching bem aplicado. A economia aparece quando o prefixo e reutilizado muitas vezes.

## Quando otimizar custo

- prompts grandes e repetitivos;
- agentes com muitos passos;
- workflows com documentacao extensa;
- analise de lots ou RAG;
- alta frequencia de chamadas.

## Quando nao otimizar antes da hora

- tarefas esporadicas;
- prototipos muito pequenos;
- casos em que clareza do prompt vale mais que microeconomia.

## Boas praticas

- reduza contexto redundante;
- use cache para prefixes estaveis;
- limite saidas ao necessario;
- divida fluxos em etapas com responsabilidade clara;
- monitore usage por workspace.

## Resumo

Custo e resultado da combinacao entre contexto, saida e features habilitadas. Melhorar custo geralmente e melhorar arquitetura de prompt e cache.
