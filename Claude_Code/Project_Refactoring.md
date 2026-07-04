# Project Refactoring

## Introdução

Refatorar com Claude Code é reorganizar código existente sem perder comportamento. O foco não é “reescrever tudo”; é diminuir acoplamento, reduzir duplicação e tornar o sistema mais fácil de evoluir.

## Conceitos fundamentais

Refatoração profissional respeita três coisas: comportamento observado, responsabilidade por camada e capacidade de teste. Se uma mudança quebra isso, deixou de ser refatoração e virou alteração funcional.

## Funcionamento interno

Claude Code ajuda porque consegue ler várias partes do projeto ao mesmo tempo: rotas, serviços, repositórios, testes e documentação. Isso é importante em refatorações transversais, onde uma mudança em um ponto tende a afetar vários outros.

## Fluxo de funcionamento

1. Identifique o cheiro de design.
2. Localize as dependências.
3. Proponha uma divisão por etapas.
4. Refatore em pequenas fatias.
5. Valide a compatibilidade.

## Exemplo prático

Um backend FastAPI com rota contendo regra de negócio e SQL direto é um candidato clássico para separação em rota, serviço e repositório.

## Quando utilizar

- funções grandes demais;
- módulos difíceis de testar;
- duplicação de lógica;
- camadas misturadas;
- mudanças repetidamente arriscadas.

## Quando não utilizar

- quando o sistema ainda não está estável o suficiente;
- quando a prioridade é entregar uma correção mínima;
- quando não há testes suficientes para proteger a mudança.

## Boas práticas

- refatore em passos pequenos;
- valide cada etapa;
- preserve contratos públicos;
- deixe decisões arquiteturais documentadas;
- use PRs separados quando fizer sentido.

## Resumo

Claude Code é útil em refatoração quando você quer velocidade de navegação e redução de trabalho mecânico, mas ainda precisa de controle humano sobre o desenho do sistema.
