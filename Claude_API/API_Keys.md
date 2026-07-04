# API Keys

## Introducao

As chaves de API sao a credencial que autentica sua aplicacao junto a Anthropic. Elas existem para separar identidade de usuario, permissao de uso e rastreio de consumo.

## Conceitos fundamentais

- Use variaveis de ambiente para manter a chave fora do codigo.
- Nunca versiona chaves em Git.
- Prefira rotacao periodica e escopos de acesso minimos.

## Funcionamento interno

A chave e enviada nas requisicoes ao endpoint da API. A biblioteca oficial e a CLI leem a chave do ambiente e a aplicacao usa essa credencial para autorizar requests e contabilizar uso.

## Exemplo em Python

```python
import os
from anthropic import Anthropic

client = Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
```

## Exemplo em TypeScript

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
	apiKey: process.env.ANTHROPIC_API_KEY,
});
```

## Quando usar

- em backend web;
- em jobs, workers e pipelines;
- em scripts de automacao;
- em ferramentas internas que chamam Claude.

## Quando nao usar

- em front-end publico;
- em repositorio versionado;
- em logs, dumps ou exemplos compartilhados sem redacao.

## Boas praticas

- use `.env` localmente e segredo gerenciado em producao;
- rotacione a chave se houver suspeita de vazamento;
- mantenha uma chave por ambiente;
- registre consumo e ownership por workspace.

## Erros comuns

- colocar a chave em README ou commit;
- misturar chave de dev e producao;
- imprimir a chave em logs;
- codificar a credencial no cliente de front-end.

## Resumo

API keys sao o primeiro controle de acesso do Claude API. Trate como segredo critico, nao como configuracao comum.
