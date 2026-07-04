# JSON Mode

## Introducao

No Claude API, o recurso oficial para JSON confiavel e Structured Outputs com `output_config.format`, nao um simples pedido textual para "responder em JSON". Isso evita parsing fraco e reduz erros de schema.

## Conceitos fundamentais

- JSON outputs controlam o formato da resposta do Claude.
- O formato e definido por JSON Schema.
- O resultado vem em `response.content[0].text` como JSON valido.

## Funcionamento interno

A API usa constrained decoding para produzir uma resposta que siga a estrutura definida. Isso e mais forte do que prompt engineering puro porque a validacao acontece no nivel de geracao.

## Exemplo em Python

```python
from anthropic import Anthropic

client = Anthropic()

response = client.messages.create(
		model="claude-opus-4-8",
		max_tokens=1024,
		messages=[
				{
						"role": "user",
						"content": "Extraia nome, email e interesse do plano de um texto de vendas."
				}
		],
		output_config={
				"format": {
						"type": "json_schema",
						"schema": {
								"type": "object",
								"properties": {
										"name": {"type": "string"},
										"email": {"type": "string"},
										"plan_interest": {"type": "string"}
								},
								"required": ["name", "email", "plan_interest"],
								"additionalProperties": False
						}
				}
		},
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
		{ role: "user", content: "Extraia nome, email e interesse do plano de um texto de vendas." }
	],
	output_config: {
		format: {
			type: "json_schema",
			schema: {
				type: "object",
				properties: {
					name: { type: "string" },
					email: { type: "string" },
					plan_interest: { type: "string" }
				},
				required: ["name", "email", "plan_interest"],
				additionalProperties: false
			}
		}
	}
});

console.log(response.content[0].text);
```

## Quando usar

- extracao estruturada;
- integracao com APIs internas;
- respostas que serao parseadas por software;
- classificacao e enriquecimento de dados.

## Quando nao usar

- quando texto livre e melhor para o usuario;
- quando o schema e excessivamente complexo;
- quando voce precisa de uma resposta narrativa;
- quando a tarefa pode ser resolvida com funcao normal e nao com schema.

## Boas praticas

- mantenha schemas simples;
- use `additionalProperties: false`;
- defina campos obrigatorios com clareza;
- limite opcionalidade;
- valide o JSON no seu backend mesmo assim.

## Comparacao

| Abordagem | Vantagem | Risco |
|---|---|---|
| prompt pedindo JSON | simples | pode quebrar parsing |
| JSON outputs | validacao forte | schema precisa ser bem definido |

## Resumo

JSON mode no uso moderno do Claude e Structured Outputs. Se o seu backend precisa de dados parseaveis, esta e a abordagem correta.
