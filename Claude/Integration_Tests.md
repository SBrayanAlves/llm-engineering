# Integration Tests

## Introducao

Testes de integracao verificam o comportamento entre componentes reais: API, banco, filas, cache e dependencias externas.

## Conceitos fundamentais

- teste unitario isola unidade;
- teste de integracao atravessa fronteiras reais;
- o objetivo e validar contratos e comportamento conjunto.

## Funcionamento interno

Claude pode ajudar a criar a malha de testes, mas o valor esta em montar cenarios que realmente atravessem a stack do sistema. Em backend Python isso geralmente inclui FastAPI, banco e fixtures.

## Estrutura tipica

1. subir dependencias de teste;
2. preparar dados;
3. chamar endpoint ou fluxo real;
4. validar saida e efeitos colaterais.

## Exemplo em Python

```python
def test_create_user(client, db_session):
	response = client.post("/users", json={"name": "Ana"})
	assert response.status_code == 201
	assert response.json()["name"] == "Ana"
```

## Quando utilizar

- endpoints criticos;
- regras com banco;
- migracoes;
- fluxos com varias camadas.

## Quando nao utilizar

- para cada regra pequena de dominio;
- quando um teste unitario e suficiente;
- quando o custo de montar o ambiente supera o valor do teste.

## Boas praticas

- mantenha fixtures pequenas;
- isole dependencia externa quando fizer sentido;
- teste o contrato, nao a implementacao interna;
- rode integracao em CI.

## Resumo

Testes de integracao protegem o caminho real do usuario. Claude ajuda a estruturar, mas o desenho do teste precisa refletir o sistema de verdade.
