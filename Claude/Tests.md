# Tests

## Introducao

Testes sao a rede de seguranca do software. Claude pode acelerar a escrita de testes, mas o valor principal e proteger comportamento importante.

## Conceitos fundamentais

- unit test: testa unidade pequena;
- integration test: testa componentes juntos;
- regression test: impede voltar a falhar;
- fixture: prepara contexto.

## Funcionamento interno

Claude ajuda a inferir casos de teste, identificar bordas e escrever suites mais completas. Em backend Python, isso normalmente envolve pytest, fixtures e cliente de teste da API.

## Exemplo em Python

```python
def test_total_is_calculated_correctly():
	assert calculate_total([10, 20]) == 30
```

## Quando utilizar

- comportamento critico;
- contratos de API;
- logica com varios caminhos;
- bugs ja encontrados;
- casos de borda.

## Quando nao utilizar

- testes triviais sem valor;
- duplicacao excessiva de cenarios;
- quando o custo de manutenção supera o valor do teste.

## Boas praticas

- teste comportamento, nao detalhes internos;
- escreva nomes claros;
- mantenha fixtures pequenas;
- cubra regressao real;
- priorize caminhos criticos do negocio.

## Comparacao

| Tipo | Melhor para |
|---|---|
| unitario | logica isolada |
| integracao | contratos entre componentes |
| regressao | bugs conhecidos |

## Resumo

Claude e forte para expandir cobertura e organizar suites, mas a prioridade deve ser sempre comportamento importante e nao numero artificial de testes.
