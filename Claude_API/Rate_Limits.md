# Rate Limits

## Introducao

Rate limits existem para proteger a plataforma e garantir uso justo. Em arquitetura de backend, eles influenciam throughput, retentativas e desenho de fila.

## Conceitos fundamentais

- limites podem variar por conta, workspace, modelo e feature;
- excesso de requisições pode gerar erro 429;
- limites de tokens tambem importam, nao apenas numero de requests.

## Funcionamento interno

A API controla a taxa de uso para evitar abuso e manter estabilidade. Quando o limite e excedido, sua aplicacao precisa desacelerar, fazer backoff ou enfileirar trabalho.

## Estratégias de projeto

| Estrategia | Quando usar |
|---|---|
| retry com backoff exponencial | picos temporarios |
| fila de jobs | processamento assíncrono |
| caching | prompts repetitivos |
| batch processing | grande volume sem latencia humana |

## Exemplo em Python

```python
import time
from anthropic import Anthropic

client = Anthropic()

for attempt in range(3):
		try:
				response = client.messages.create(
						model="claude-opus-4-8",
						max_tokens=256,
						messages=[{"role": "user", "content": "Resuma este texto."}],
				)
				break
		except Exception:
				time.sleep(2 ** attempt)
```

## Exemplo em TypeScript

```typescript
const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

for (let attempt = 0; attempt < 3; attempt++) {
	try {
		const response = await client.messages.create({
			model: "claude-opus-4-8",
			max_tokens: 256,
			messages: [{ role: "user", content: "Resuma este texto." }]
		});
		break;
	} catch {
		await sleep(2 ** attempt * 1000);
	}
}
```

## Quando utilizar

- quando a aplicacao faz alto volume de chamadas;
- quando varios usuarios compartilham a mesma chave;
- quando voce quer proteger o sistema contra picos.

## Quando nao utilizar

- em prototipos pequenos sem necessidade de controle extra;
- quando a latencia humana importa mais que throughput.

## Boas praticas

- trate 429 como sinal para desacelerar;
- use cache e batching quando fizer sentido;
- monitore consumo por workspace;
- limite concorrencia em jobs intensivos.

## Resumo

Rate limits moldam a arquitetura operacional do seu uso da API. O desenho certo e o que evita tempestades de requests e retentativas agressivas.
