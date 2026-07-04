# Code Review

## Introducao

Code review assistido por Claude e o uso do modelo para identificar bugs, riscos, inconsistencias e melhorias antes do merge.

## Conceitos fundamentais

- leia o diff, nao o repo inteiro;
- avalie impacto e regressao;
- diferencie estilo de bug real;
- considere testes ausentes como risco.

## Funcionamento interno

Claude pode resumir um PR, apontar areas de risco e sugerir perguntas de revisao. O valor maior e acelerar triagem, nao substituir engenharia.

## Fluxo de revisão

1. Ler o diff.
2. Entender o objetivo do PR.
3. Identificar efeitos colaterais.
4. Conferir testes e validação.
5. Priorizar riscos.

## Exemplo de prompt

```text
Review this PR for bugs, regressions, missing tests and architecture issues. Focus on behavior, not style.
```

## Quando utilizar

- PRs grandes;
- revisao de backlog;
- triagem de PRs em CI;
- primeira passada antes da revisao humana.

## Quando nao utilizar

- mudancas extremamente sensiveis sem revisao humana direta;
- diffs com contexto insuficiente;
- quando a analise automatica precisa ser estritamente deterministica.

## Boas praticas

- peça que Claude priorize bugs sobre estilo;
- use como triagem, nao como aprovacao final;
- valide hotspots: auth, banco, concorrencia, erro e compatibilidade.

## Resumo

Claude acelera code review quando o objetivo e encontrar risco real rapido. A decisao final continua sendo humana.
