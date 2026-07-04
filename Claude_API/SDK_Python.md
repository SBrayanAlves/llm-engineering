# SDK Python

## Introducao

O SDK Python e a maneira mais natural de integrar Claude em backends Python. Ele expõe a Messages API, streaming, parsing estruturado e tool use com uma ergonomia boa para FastAPI, workers e scripts.

## Conceitos fundamentais

- `Anthropic()` cria o cliente;
- `messages.create()` faz chamadas simples;
- `messages.stream()` recebe resposta incremental;
- `messages.parse()` ajuda com structured outputs.

## Funcionamento interno

O SDK encapsula headers, serialização, parsing de resposta e streaming SSE. Isso reduz erro de integracao e deixa o codigo de negocio mais legivel.

## Exemplo basico

```python
from anthropic import Anthropic

client = Anthropic()

response = client.messages.create(
	model="claude-opus-4-8",
	max_tokens=256,
	messages=[{"role": "user", "content": "Resuma este texto."}],
)

print(response.content[0].text)
```

## Exemplo com parse estruturado

```python
from pydantic import BaseModel
from anthropic import Anthropic


class ContactInfo(BaseModel):
	name: str
	email: str


client = Anthropic()
response = client.messages.parse(
	model="claude-opus-4-8",
	max_tokens=1024,
	messages=[{"role": "user", "content": "Extraia nome e email."}],
	output_format=ContactInfo,
)

print(response.parsed_output)
```

## Exemplo com streaming

```python
client = Anthropic()

with client.messages.stream(
	model="claude-opus-4-8",
	max_tokens=1024,
	messages=[{"role": "user", "content": "Escreva um resumo longo."}],
) as stream:
	for text in stream.text_stream:
		print(text, end="", flush=True)
```

## Quando utilizar

- API backend em Python;
- pipelines assicronos;
- tooling interno;
- experimentacao controlada;
- integracao com Pydantic e FastAPI.

## Boas praticas

- mantenha o cliente centralizado;
- trate excecoes de rede e rate limit;
- use parse quando precisar de JSON consistente;
- use stream para latencia percebida menor;
- separe camada de orquestracao da camada de negocio.

## Erros comuns

- misturar parsing manual com schema ja suportado pelo SDK;
- esquecer de tratar timeouts e 429;
- colocar log sensivel em responses completas;
- usar o SDK como se fosse apenas um wrapper de requests.

## Resumo

O SDK Python e o caminho mais direto para incorporar Claude em um backend profissional em Python, com menos boilerplate e mais seguranca de integracao.
