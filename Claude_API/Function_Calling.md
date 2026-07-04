# Function Calling

## Introducao

Function calling no ecossistema Claude e a pratica de permitir que o modelo solicite chamadas a funcoes ou ferramentas com entrada estruturada. No Claude API moderno, isso aparece como tool use.

## Conceitos fundamentais

- a funcao e descrita por um schema;
- Claude decide quando chamar a ferramenta;
- sua aplicacao executa a acao e devolve um `tool_result`.

## Funcionamento interno

O modelo produz um bloco `tool_use` com nome da ferramenta e input estruturado. O backend executa a funcao real, envia o resultado e o modelo continua a resposta. Esse round trip permite integrar Claude com banco, APIs, busca, sistemas internos e automacao.

## Exemplo em Python

```python
from anthropic import Anthropic

client = Anthropic()

tools = [
	{
		"name": "get_weather",
		"description": "Get the current weather in a location",
		"input_schema": {
			"type": "object",
			"properties": {
				"location": {"type": "string"}
			},
			"required": ["location"],
			"additionalProperties": False,
		},
	}
]

response = client.messages.create(
	model="claude-opus-4-8",
	max_tokens=1024,
	tools=tools,
	messages=[{"role": "user", "content": "Qual o clima em Sao Paulo?"}],
)
```

## Exemplo de ciclo

1. Claude pede a funcao.
2. Seu backend executa.
3. Seu backend envia o resultado.
4. Claude sintetiza a resposta final.

## Quando utilizar

- quando a resposta depende de dado externo;
- quando voce precisa de acao e nao apenas texto;
- quando o sistema precisa chamar banco, API ou servico.

## Quando nao utilizar

- quando o texto final ja resolve a tarefa;
- quando a ferramenta nao e confiavel ou nao ha tratamento de erro;
- quando a schema e excessivamente complexa para o beneficio gerado.

## Boas praticas

- mantenha schemas pequenos e claros;
- descreva bem cada ferramenta;
- valide o input antes de executar a funcao;
- trate falhas da ferramenta como primeira classe;
- use `strict: true` quando schema exato for importante.

## Comparacao

| Abordagem | Melhor para | Limite |
|---|---|---|
| prompt puro | resumo, explicacao | nao executa acao |
| function calling | integracao com sistemas | exige orquestracao de backend |

## Resumo

Function calling transforma Claude em orquestrador de ações externas. O modelo decide, seu backend executa, e o resultado volta para a resposta final.
