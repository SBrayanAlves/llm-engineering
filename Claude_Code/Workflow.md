# Workflow no Claude Code

## Introdução

O workflow do Claude Code é a forma de organizar exploração, planejamento, edição, validação e entrega em um ciclo curto e auditável. Em vez de tratar o agente como um chat genérico, trate-o como parte do processo de engenharia.

Este arquivo funciona como visão geral. Os detalhes operacionais ficam nos tópicos específicos desta pasta:

- [installation.md](installation.md)
- [Commands.md](Commands.md)
- [Permissions.md](Permissions.md)
- [Plan.md](Plan.md)
- [Sessions.md](Sessions.md)
- [Git_Integration.md](Git_Integration.md)
- [Project_Refactoring.md](Project_Refactoring.md)

## Como pensar no fluxo

1. Entenda o problema.
2. Leia o contexto mínimo necessário.
3. Defina um plano quando o escopo for amplo.
4. Faça a alteração mínima útil.
5. Valide com testes ou lint.
6. Revise o impacto antes de seguir.
7. Registre a decisão no repositório.

## Onde isso se encaixa no backend

Em projetos Python, o workflow aparece ao mexer em FastAPI, PostgreSQL, testes, migrações e integrações com Git. O valor está em reduzir retrabalho mecânico e aumentar previsibilidade, não em “gerar código” sem critério.

## Regra prática

Se a tarefa for pequena, edite e valide.
Se a tarefa atravessar várias camadas, explore primeiro e depois execute em passos.
