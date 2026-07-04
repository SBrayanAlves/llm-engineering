# Messages API

## Introducao

A Messages API e a interface principal para conversar com Claude por meio de mensagens estruturadas. Ela substitui a ideia de prompt unico por uma sequencia de mensagens com roles, blocos e metadados.

## Conceitos fundamentais

- `messages` representa o historico da interacao.
- Cada mensagem tem `role` e `content`.
- A resposta inclui `stop_reason`, `usage` e blocos de conteudo.

## Funcionamento interno

Claude le a sequencia de mensagens, aplica o system prompt e gera uma resposta em blocos. Esses blocos podem ser texto, tool use, tool result, thinking ou saídas estruturadas.

```mermaid
flowchart TD
		A[System prompt] --> B[Mensagens do usuario e assistente]
		B --> C[Claude processa contexto]
		C --> D[Responde com blocos]
		D --> E[Texto, tool_use ou structured output]
```

## Exemplo em Python

```python
from anthropic import Anthropic

client = Anthropic()

response = client.messages.create(
		model="claude-opus-4-8",
		max_tokens=1024,
		messages=[
				{"role": "user", "content": "Explique o que e um token em IA."}
		],
)

print(response.content[0].text)
```

## Exemplo em TypeScript

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
	model: "claude-opus-4-8",
	max_tokens: 1024,
	messages: [
		{ role: "user", content: "Explique o que e um token em IA." }
	]
});

console.log(response.content);
```

## Quando usar

- chat backend;
- automacao de escrita;
- classificacao;
- extracao;
- workflows com ferramentas.

## Quando nao usar

- quando uma unica chamada nao representa a unidade de trabalho;
- quando voce precisa apenas de conteudo transacional simples sem contexto continuo;
- quando um formato de resposta mais estrito e melhor servido por structured outputs.

## Boas praticas

- mantenha `messages` curtas e relevantes;
- use roles corretamente;
- separe instrucoes fixas de dados variaveis;
- cheque `usage` e `stop_reason` depois da resposta.

## Erros comuns

- mandar contexto redundante em toda chamada;
- misturar instrucao e dado sem delimitacao;
- ignorar `max_tokens` e cortar resposta no meio;
- tratar a resposta como texto puro quando ela pode ter multiplos blocos.

## Resumo

A Messages API e a base de quase todo fluxo com Claude. O formato de mensagens permite controlar contexto, ferramentas e saida com muito mais precisao do que um prompt unico.
