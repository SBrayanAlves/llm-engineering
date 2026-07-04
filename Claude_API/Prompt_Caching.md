# Prompt Caching

## Introducao

Prompt caching reduz custo e latencia ao reutilizar prefixes estaveis do prompt. Ele e especialmente util em conversas longas, RAG, tools e workloads repetitivos.

## Conceitos fundamentais

- automatic caching: define um breakpoint no topo do request e a API move o cache quando a conversa cresce;
- explicit cache breakpoints: voce define exatamente quais blocos podem ser cacheados;
- TTL: 5 minutos por padrao ou 1 hora em cenarios suportados.

## Funcionamento interno

A API calcula hashes do prefixo do prompt. Se o mesmo prefixo aparecer novamente dentro da janela de cache, a parte repetida vira cache read. Se houver mudanca antes do breakpoint, o cache e invalidado a partir dali.

```mermaid
flowchart TD
	A[Prefixo estavel] --> B[cache_control]
	B --> C[Hash do prefixo]
	C --> D{Mesma sequencia voltou?}
	D -- Sim --> E[cache_read]
	D -- Nao --> F[cache_creation]
```

## Exemplo em Python

```python
from anthropic import Anthropic

client = Anthropic()

response = client.messages.create(
	model="claude-opus-4-8",
	max_tokens=1024,
	cache_control={"type": "ephemeral"},
	system="Voce e um assistente tecnico que responde com base em um contexto longo e estavel.",
	messages=[
		{"role": "user", "content": "Explique os pontos principais deste documento."}
	],
)
```

## Quando usar

- system prompts longos;
- contextos com muitos exemplos;
- RAG com documentos grandes;
- conversas iterativas;
- tool definitions repetidas.

## Quando nao usar

- prompts curtos e pouco repetidos;
- contexto que muda a cada chamada;
- quando a complexidade de schema ou TTL nao compensa a economia.

## Boas praticas

- coloque o cache no ultimo bloco estavel;
- use automatic caching para conversas crescentes;
- mantenha o contexto estavel na parte cacheada;
- acompanhe `cache_read_input_tokens` e `cache_creation_input_tokens`.

## Erros comuns

- marcar como cacheado um bloco que muda toda requisicao;
- usar cache sem volume suficiente para gerar ganho;
- esquecer que mudar tool_choice, imagens ou schema invalida cache.

## Comparacao

| Estrategia | Vantagem | Quando preferir |
|---|---|---|
| automatic caching | simples | conversas e fluxos continuos |
| explicit breakpoints | controle fino | RAG, tools, prefixos estaveis por parte |

## Resumo

Prompt caching e um recurso de arquitetura, nao um detalhe de otimizacao. Use quando houver prefixo estavel e repeticao suficiente para justificar a cache.
