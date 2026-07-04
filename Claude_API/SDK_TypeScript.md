# SDK TypeScript

## Introducao

O SDK TypeScript e a escolha natural para backends Node.js, workers e integracoes de produto que precisam de tipagem forte e bom suporte a structured outputs.

## Conceitos fundamentais

- `new Anthropic()` cria o cliente;
- `messages.create()` chama a API;
- `messages.stream()` suporta SSE;
- `messages.parse()` trabalha bem com Zod e JSON Schema.

## Funcionamento interno

O SDK lida com autenticacao, serializacao e tipos de retorno. Quando voce usa `parse`, ele ajuda a transformar a resposta em dado tipado, reduzindo erros de parsing na borda da aplicacao.

## Exemplo basico

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
	model: "claude-opus-4-8",
	max_tokens: 256,
	messages: [{ role: "user", content: "Resuma este texto." }],
});

console.log(response.content);
```

## Exemplo com Zod

```typescript
import { z } from "zod";
import Anthropic from "@anthropic-ai/sdk";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";

const ContactSchema = z.object({
	name: z.string(),
	email: z.string(),
});

const client = new Anthropic();

const response = await client.messages.parse({
	model: "claude-opus-4-8",
	max_tokens: 1024,
	messages: [{ role: "user", content: "Extraia nome e email." }],
	output_config: { format: zodOutputFormat(ContactSchema) },
});

console.log(response.parsed_output);
```

## Exemplo com streaming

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

- APIs Node.js;
- edge functions;
- produtos com tipagem forte;
- automacoes com tool use;
- validação de saída em JSON.

## Boas praticas

- combine `parse` com Zod quando o contrato importar;
- trate erro de rede e parsing separadamente;
- mantenha o schema perto da camada de dominio;
- use streaming para UX e jobs longos.

## Erros comuns

- depender de `any` em vez de tipos explicitamente validos;
- usar schema grande demais sem necessidade;
- esquecer que o SDK pode transformar schemas;
- misturar negocio com apresentação da resposta.

## Resumo

O SDK TypeScript e forte quando voce quer tipagem, validação e integração limpa com aplicações Node modernas.
