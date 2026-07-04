# ADR

## Introducao

ADR, Architecture Decision Record, e um registro curto de uma decisao de arquitetura. Em um fluxo com Claude, ADR serve para transformar conversa em conhecimento persistente.

## Conceitos fundamentais

- contexto: qual problema existia;
- decisao: o que foi escolhido;
- consequencias: o que melhora e o que piora.

## Funcionamento interno

Um ADR evita que a mesma discussao arquitetural precise ser refeita em cada sprint. Claude pode ajudar a redigir o documento, mas a decisao precisa ser humana e justificavel.

## Estrutura util

1. titulo;
2. status;
3. contexto;
4. decisao;
5. alternativas consideradas;
6. consequencias.

## Exemplo em backend Python

```text
Contexto: a rota FastAPI mistura regra de negocio com acesso ao banco.
Decisao: separar em controller, service e repository.
Consequencia: mais arquivos, melhor teste e menor acoplamento.
```

## Quando utilizar

- mudancas arquiteturais;
- decisao de frameworks e libs;
- padronizacao de camadas;
- migroes estruturais.

## Quando nao utilizar

- ajustes triviais;
- correcoes sem impacto duradouro;
- detalhes operacionais que mudam toda semana.

## Boas praticas

- escreva curto;
- documente a razao, nao so a escolha;
- compare alternativas;
- revise ADRs quando o contexto mudar.

## Resumo

ADR transforma conhecimento arquitetural em artefato versionavel. Claude e util para redigir, mas nao para decidir sozinho.
