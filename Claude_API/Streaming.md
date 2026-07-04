# Streaming

## Introducao

Streaming permite receber a resposta de Claude aos poucos, em vez de esperar o texto final completo. Isso melhora latencia percebida e abre espaco para UIs responsivas e processamento incremental.

## Conceitos fundamentais

- o stream usa server-sent events;
- eventos chegam em blocos;
- você pode ler texto, tool use e thinking conforme a resposta cresce.

## Funcionamento interno

O fluxo tipico passa por `message_start`, `content_block_start`, varios `content_block_delta`, `content_block_stop`, `message_delta` e `message_stop`. Em tool use e structured outputs, alguns delta events carregam JSON parcial.

```mermaid
sequenceDiagram
		participant App as App
		participant API as Claude API
		App->>API: request com stream=true
		API-->>App: message_start
		API-->>App: content_block_delta
		API-->>App: content_block_delta
		API-->>App: message_stop
```

## Exemplo em Python

```python
from anthropic import Anthropic

client = Anthropic()

with client.messages.stream(
		model="claude-opus-4-8",
		max_tokens=1024,
		messages=[{"role": "user", "content": "Escreva um resumo longo."}],
) as stream:
		for text in stream.text_stream:
				print(text, end="", flush=True)
```

## Exemplo em TypeScript

```typescript
const stream = client.messages.stream({
	model: "claude-opus-4-8",
	max_tokens: 1024,
	messages: [{ role: "user", content: "Escreva um resumo longo." }],
});

for await (const event of stream) {
	if (event.type === "content_block_delta" && event.delta.type === "text_delta") {
		process.stdout.write(event.delta.text);
	}
}
```

## Quando utilizar

- chats interativos;
- respostas longas;
- observabilidade de tool use;
- UX com feedback imediato;
- processamentos grandes.

## Quando nao utilizar

- quando a resposta precisa ser atômica e curtissima;
- quando seu backend nao lida bem com conexoes longas;
- quando o consumidor final nao precisa de progressividade.

## Boas praticas

- acumule os eventos corretamente;
- trate eventos desconhecidos com tolerancia;
- considere retry/resume para falhas de rede;
- use streaming junto com logging e correlacao de request.

## Erros comuns

- assumir que stream e texto puro;
- ignorar eventos de erro;
- nao acumular JSON parcial em tool use;
- quebrar a conexao sem estrategia de recuperacao.

## Resumo

Streaming e a forma certa de reduzir latencia percebida e lidar com respostas longas ou agenticas.
