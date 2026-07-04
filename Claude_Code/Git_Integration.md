# Git Integration

## Introdução

Claude Code trabalha bem com Git porque mudanças de software quase sempre precisam terminar em branch, commit e pull request. A integração não é cosmética; ela faz parte do fluxo de engenharia.

## Conceitos fundamentais

- branch para isolar mudanças;
- diff para revisar impacto;
- commit para registrar um ponto estável;
- PR para revisão humana;
- merge conflict para resolver divergências entre linhas de desenvolvimento.

## Funcionamento interno

O agente lê o estado do repositório, identifica mudanças, sugere arquivos afetados e pode ajudar na escrita de mensagens de commit ou na resolução de conflitos. O valor real está em reduzir o custo de coordenação entre leitura de código, validação e histórico Git.

## Fluxo de funcionamento

```mermaid
flowchart TD
	A[Alterações locais] --> B[Claude lê diff]
	B --> C[Analisa impacto]
	C --> D[Corrige código ou testes]
	D --> E[Valida]
	E --> F[Commit ou PR]
```

## Casos de uso

- revisar alterações antes do commit;
- escrever mensagem de commit mais clara;
- ajudar a dividir uma mudança grande em commits menores;
- diagnosticar conflitos de merge;
- resumir PR para revisão.

## Exemplo simples

```text
what files have I changed?
commit my changes with a descriptive message
help me resolve merge conflicts
```

## Exemplo profissional

Em um backend Python, use um branch curto para uma feature, rode testes antes do commit e descreva no PR o objetivo, os riscos e os arquivos tocados. Isso ajuda Claude Code a colaborar sem transformar o histórico do Git em ruído.

## Boas práticas

- mantenha branches pequenas;
- commit mais cedo quando a alteração já estiver validada;
- use PRs curtos e revisáveis;
- inclua evidências de teste no PR;
- evite misturar refatoração com feature se isso puder ser separado.

## Comparação

| Estratégia | Vantagem | Risco |
|---|---|---|
| um commit grande | rápido de criar | difícil de revisar |
| commits pequenos | fácil de auditar | exige mais disciplina |

## Resumo

Git é o sistema de rastreabilidade do workflow. Claude Code ajuda mais quando o repositório está organizado em mudanças pequenas e verificáveis.
