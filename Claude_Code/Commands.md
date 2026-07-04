# Commands

## Introdução

Os comandos do Claude Code existem para controlar o contexto, navegar entre sessões e ajustar o fluxo de trabalho sem sair do ambiente do agente.

## Conceitos fundamentais

Os comandos se dividem em dois grupos:

- comandos de sessão, executados dentro do Claude Code;
- comandos de shell, executados no terminal.

### Comandos de sessão mais importantes

| Comando | Uso |
|---|---|
| `/help` | lista comandos e ajuda rápida |
| `/clear` | limpa o histórico da sessão atual |
| `/compact` | resume o histórico para reduzir contexto |
| `/context` | mostra o que está consumindo contexto |
| `/resume` | abre o seletor de sessões ou retoma uma conversa |
| `/branch` | cria uma variação da conversa |
| `/rename` | renomeia a sessão |
| `/permissions` | mostra e administra regras de permissão |
| `/export` | exporta a conversa |
| `/cd` | troca o diretório de trabalho da sessão |

## Funcionamento interno

Os comandos não são atalhos soltos: eles controlam estado da sessão, persistência e acesso ao projeto. `/compact` reduz o volume de contexto preservando o essencial. `/resume` procura sessões persistidas no projeto. `/branch` cria uma linha paralela de investigação sem destruir o caminho anterior.

## Fluxo de funcionamento

1. Você inicia a sessão com `claude`.
2. Explora o código.
3. Usa comandos para organizar contexto e navegação.
4. Executa alterações pequenas.
5. Volta com `/context`, `/compact` ou `/resume` quando necessário.

## Exemplo simples

```text
/help
/context
/compact
tell me what changed in the auth flow
```

## Boas práticas

- Use `/compact` quando o histórico ficar pesado.
- Use `/resume` para continuar trabalho anterior sem repetir contexto.
- Use `/branch` quando quiser testar uma hipótese sem perder a linha principal.
- Use `/permissions` para revisar o que o agente pode fazer.

## Erros comuns

- esquecer que a sessão pode crescer rápido;
- usar `/clear` quando um resumo bastaria;
- alternar de tarefa sem renomear a sessão;
- tratar comandos como se fossem apenas atalhos visuais.

## Resumo

Os comandos são o painel de controle do workflow. Eles ajudam a manter sessões curtas, recuperáveis e seguras.
