# PRs Analysis

## Introducao

Analise de PRs com Claude e uma forma de obter um parecer rapido sobre risco, cobertura e impacto antes da revisao humana detalhada.

## Conceitos fundamentais

- separar impacto funcional de estilo;
- checar testes ausentes;
- observar arquivos tocados juntos;
- procurar regressao plausivel.

## Funcionamento interno

Claude pode ler o diff, resumir o comportamento e apontar onde a mudanca pode falhar. Isso economiza tempo quando o PR e grande ou quando a equipe precisa priorizar revisao.

## Fluxo

1. Leia o diff.
2. Resuma a intencao.
3. Liste riscos.
4. Destaque testes e lacunas.
5. Sugira perguntas de follow-up.

## Exemplo de prompt

```text
Analyze this PR for regressions, missing tests, and architecture issues. Prioritize user-facing behavior.
```

## Quando utilizar

- triagem de PR grande;
- revisao em massa;
- pipelines de code review;
- PRs com muitas mudancas mecânicas.

## Quando nao utilizar

- quando a mudanca e minima e o custo da analise extra nao compensa;
- quando ha dados confidenciais demais para expor no prompt;
- quando a revisao precisa ser inteiramente manual por politica.

## Boas praticas

- peça sempre resumo do impacto;
- destaque arquivos com risco alto;
- use como filtro, nao como aprovacao;
- compare o diff com a intencao do PR.

## Resumo

Claude acelera a leitura de PRs, mas a qualidade do parecer depende da clareza do diff e da qualidade das perguntas.
