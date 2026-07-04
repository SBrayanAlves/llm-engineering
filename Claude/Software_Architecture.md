# Software Architecture

## Introducao

Arquitetura de software e a forma como o sistema distribui responsabilidades, dependencias e limites. Claude e util para analisar trade-offs, mas arquitetura continua sendo disciplina de engenharia e produto.

## Conceitos fundamentais

- camadas;
- acoplamento;
- coesao;
- contrato;
- escalabilidade;
- observabilidade.

## Funcionamento interno

Claude pode ler um sistema, identificar padroes e apontar inconsistencias de desenho. Em backend Python isso ajuda a avaliar FastAPI, serviços, repositories, eventos, filas e integrações.

## Padrões comuns

| Padrao | Uso |
|---|---|
| controller/service/repository | separar transporte, regra e persistencia |
| hexagonal | isolar dominio das infraestruturas |
| event-driven | desacoplar sistemas por eventos |
| modular monolith | crescer com limites claros |

## Exemplo

```text
FastAPI router -> service -> repository -> PostgreSQL
```

## Quando utilizar

- desenho de sistema;
- revisão de limites entre componentes;
- migracoes de arquitetura;
- definicao de padroes do time.

## Quando nao utilizar

- para escolher detalhes de implementacao isolados;
- quando o produto ainda nao estabilizou;
- quando a discussao precisa de mediacao de negocio.

## Boas praticas

- escreva decision records;
- preserve fronteiras claras;
- documente dependencias proibidas;
- modele arquitetura ao redor de uso real e nao de moda tecnica.

## Resumo

Claude e melhor usado como assistente de analise arquitetural, nao como arbitro final do desenho do sistema.
