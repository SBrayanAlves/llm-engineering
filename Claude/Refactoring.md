# Refactoring

## Introducao

Refatoracao e a mudanca da estrutura interna do codigo sem alterar o comportamento externo esperado. Com Claude, isso vira um processo mais rapido de leitura, proposta e execucao em etapas.

## Conceitos fundamentais

- separar responsabilidades;
- reduzir duplicacao;
- melhorar testabilidade;
- manter contrato publico.

## Funcionamento interno

Claude ajuda a localizar codigo redundante, sugerir divisao de camadas e transformar mudancas grandes em pequenos passos. O ganho vem da leitura transversal e da capacidade de resumir dependencias.

## Fluxo

1. identifique o cheiro de design;
2. defina o objetivo da refatoracao;
3. altere uma fatia de cada vez;
4. rode testes a cada passo;
5. revise impacto e legibilidade.

## Exemplo em Python

```python
def handle_order(order):
	validate(order)
	charge(order)
	save(order)
```

Esse tipo de funcao costuma ser candidata a separacao em service e repository.

## Quando utilizar

- funcoes longas;
- logica misturada com I/O;
- duplicacao de regras;
- testes dificeis de manter.

## Quando nao utilizar

- quando a prioridade e corrigir um bug urgente;
- quando nao ha cobertura minima de teste;
- quando a estrutura ainda esta em definicao.

## Boas praticas

- faça refatoracao guiada por teste;
- mantenha cada passo pequeno;
- preserve a API externa;
- registre a decisao se ela mudar o desenho da arquitetura.

## Resumo

Claude e forte em refatoracao quando o problema e de leitura, repeticao e reorganizacao, nao de decisao arquitetural sozinho.
