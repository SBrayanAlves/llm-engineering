# Sessions

## Introdução

Sessões são a unidade de continuidade do Claude Code. Elas guardam o histórico de trabalho para que você possa retomar, ramificar ou compactar o contexto sem começar do zero.

## Conceitos fundamentais

- sessão salva conversa, contexto e decisões;
- `/resume` retoma trabalho anterior;
- `/branch` cria uma variação;
- `/compact` reduz o histórico;
- `/clear` reinicia a conversa atual.

## Funcionamento interno

As sessões são persistidas localmente e ficam associadas ao projeto. Isso permite trabalhar em paralelo em tarefas diferentes, voltar depois de uma pausa e manter rastreabilidade do que foi feito.

## Fluxo de funcionamento

1. Comece uma sessão no projeto.
2. Explore e altere o código.
3. Continue com `/resume` quando voltar.
4. Use `/branch` para caminhos alternativos.
5. Use `/compact` quando o contexto crescer demais.

## Exemplo

```text
/resume
/branch try-alternative-query
/compact
```

## Quando utilizar

- tarefas longas;
- investigações com várias hipóteses;
- trabalho dividido em etapas;
- revisão de mudanças após interrupção;
- execução paralela de alternativas.

## Quando não utilizar

- quando você quer um início limpo e o histórico já não ajuda;
- quando a sessão contém ruído demais;
- quando o contexto acumulado está escondendo a decisão atual.

## Boas práticas

- nomeie sessões importantes;
- compacte antes de ficar com muito ruído;
- use branch para experimentos;
- registre aprendizados no repositório.

## Resumo

Sessões são o mecanismo de continuidade do workflow. Saber quando retomar, ramificar ou compactar é uma habilidade operacional importante.
