# Permissions

## Introdução

As permissões do Claude Code controlam o que o agente pode ler, alterar e executar. Esse é um tópico central porque o workflow profissional depende de liberdade com limites.

## Conceitos fundamentais

O sistema oficial usa regras para `allow`, `ask` e `deny`, avaliadas nessa ordem de restrição. Além disso, existem modos de permissão que mudam o comportamento padrão do agente.

| Tipo | Efeito |
|---|---|
| allow | permite a ação sem prompt |
| ask | pede confirmação |
| deny | bloqueia a ação |

## Funcionamento interno

As permissões não são instruções vagas; são regras aplicadas pelo Claude Code. A precedência importa: `deny` vence `ask`, que vence `allow`. Isso evita que uma regra mais permissiva enfraqueça uma política mais restritiva.

## Modos de permissão

- `default`: comportamento padrão com aprovações conforme necessário;
- `acceptEdits`: aceita edições e alguns comandos de filesystem comuns;
- `plan`: explora sem editar;
- `auto`: aprova com checagens adicionais;
- `dontAsk`: só usa o que já está pré-aprovado;
- `bypassPermissions`: minimiza prompts, mas é arriscado e deve ficar restrito a ambientes isolados.

## Exemplo de regra

```json
{
	"permissions": {
		"allow": ["Bash(npm run *)"],
		"deny": ["Bash(git push *)"]
	}
}
```

## Quando utilizar

- em times que precisam controlar risco;
- quando o agente trabalha perto de arquivos sensíveis;
- em fluxos com shell, rede ou alterações em massa;
- quando você quer padronizar comportamentos entre desenvolvedores.

## Quando não utilizar

- permissões amplas em máquinas com segredos reais;
- `bypassPermissions` fora de ambientes isolados;
- regras muito genéricas quando a política precisa ser precisa.

## Boas práticas

- mantenha a política mínima necessária;
- prefira negar comandos sensíveis por padrão;
- revise permissões por projeto;
- combine permissões com sandboxing quando houver shell e rede.

## Erros comuns

- acreditar que prompt substitui política;
- usar regra ampla demais para conforto;
- misturar permissões com documentação de workflow;
- esquecer que deny sempre tem prioridade.

## Resumo

Permissões são a camada que transforma Claude Code em ferramenta confiável para uso real. Sem elas, o workflow fica frágil.
