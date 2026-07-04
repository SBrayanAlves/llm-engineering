# Debug

## Introducao

Debug com Claude e o uso do modelo para investigar sintomas, localizar causa raiz e propor correcoes com o menor salto possivel entre problema e fix.

## Conceitos fundamentais

- sintoma nao e causa;
- reproduzir antes de corrigir;
- isolar a menor superficie possivel;
- validar a hipotese com teste.

## Funcionamento interno

Claude ajuda a ler stack traces, correlacionar arquivos e sugerir hipoteses. Em backend Python, isso pode significar seguir a trilha rota -> service -> repository -> banco -> teste.

## Fluxo de debug

1. Capture o erro.
2. Reproduza o problema.
3. Reduza o escopo.
4. Formule hipoteses.
5. Corrija e teste.

## Exemplo em Python

```python
def get_user(user_id: int):
	user = repository.fetch(user_id)
	if user is None:
		raise ValueError("user not found")
	return user
```

Se o erro acontece em runtime, Claude pode ajudar a localizar se a falha esta na entrada, no repository ou em dados ausentes.

## Quando utilizar

- erros intermitentes;
- stack traces extensos;
- falhas de teste;
- comportamento inesperado em produção ou staging.

## Quando nao utilizar

- quando o problema ainda nao foi reproduzido;
- quando voce precisa antes de monitoramento ou log adicional;
- quando a investigação exige acesso que nao deve entrar no prompt.

## Boas praticas

- use logs e erros reais;
- mantenha a analise local ao trecho afetado;
- peça hipoteses e nao respostas absolutas;
- valide cada fix com teste.

## Resumo

Claude e bom para acelerar raciocinio de debug, desde que voce mantenha disciplina de reproducao e validacao.
