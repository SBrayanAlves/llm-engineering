# Tool Use

## Introducao

Tool use e o mecanismo que permite Claude chamar funcoes, ferramentas ou servicos externos. Ele e a base de workflows agenticos reais.

## Conceitos fundamentais

- tools descrevem capacidades externas;
- Claude decide quando chamar a ferramenta;
- sua aplicacao ou a infraestrutura da Anthropic executa a acao;
- o resultado volta como `tool_result`.

## Funcionamento interno

No modelo atual, existem ferramentas client-side e server-side. Ferramentas do cliente executam no seu backend. Ferramentas do servidor rodam na infraestrutura da Anthropic. Isso muda custo, latencia, controle e modelo de confianca.

## Comparacao

| Tipo | Onde executa | Controle | Exemplo |
|---|---|---|---|
| client tool | sua aplicacao | alto | consulta a banco, API interna |
| server tool | Anthropic | menor | web search, web fetch |

## Exemplo em Python

```python
from anthropic import Anthropic

client = Anthropic()

tools = [
	{
		"name": "get_weather",
		"description": "Get weather for a city",
		"input_schema": {
			"type": "object",
			"properties": {"city": {"type": "string"}},
			"required": ["city"],
			"additionalProperties": False,
		},
	}
]

response = client.messages.create(
	model="claude-opus-4-8",
	max_tokens=1024,
	tools=tools,
	messages=[{"role": "user", "content": "Qual o clima em Curitiba?"}],
)
```

## Quando Claude usa ferramentas

Com `tool_choice: auto`, Claude chama ferramentas quando a pergunta mapeia bem para a capacidade descrita e a resposta nao está confiavelmente no contexto. Se voce quiser forcar uma chamada, pode configurar a escolha de ferramenta de forma mais restritiva.

## Quando utilizar

- buscar dados atualizados;
- consultar sistemas internos;
- rodar funcoes do seu backend;
- validar informação antes de responder;
- construir agentes que agem.

## Quando nao utilizar

- quando texto puro resolve;
- quando a ferramenta nao tem bom contrato;
- quando a operacao e cara, lenta ou arriscada sem necessidade.

## Boas praticas

- descreva a ferramenta com clareza;
- mantenha schemas pequenos;
- trate erros e retornos vazios;
- use `strict: true` quando a entrada precisa ser exata;
- separe ferramentas de leitura e escrita.

## Relacao com structured outputs

Tool use resolve como Claude chama funcoes. Structured outputs resolve como Claude deve formatar a resposta final. Em fluxos profissionais, os dois se complementam.

## Resumo

Tool use e a ponte entre linguagem natural e acao computavel. Sem ele, Claude explica; com ele, Claude opera.
