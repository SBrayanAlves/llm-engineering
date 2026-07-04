# Document Generation

## Introducao

Geracao de documentos com Claude e a pratica de transformar conhecimento tecnico em README, guias, notas de release, playbooks e documentacao de API.

## Conceitos fundamentais

- documentacao boa e operacional;
- explica o como e o por que;
- precisa refletir o codigo real;
- deve ser atualizavel.

## Funcionamento interno

Claude pode ler codigo, extrair intencao e gerar texto coerente. O maior risco e documentacao bonita mas errada; por isso a geracao precisa ser seguida de revisao humana.

## Fluxo de trabalho

1. Leia o codigo fonte.
2. Identifique publicos e objetivos.
3. Escreva a estrutura.
4. Gere exemplos reais.
5. Revise consistencia com o sistema.

## Exemplo de uso

```text
Generate a README for a FastAPI backend that explains setup, environment variables, endpoints and test commands.
```

## Quando utilizar

- documentacao de onboarding;
- guias de operacao;
- exemplos de uso;
- changelogs;
- notas de arquitetura.

## Quando nao utilizar

- quando o codigo ainda esta mudando muito;
- quando a documentacao precisa de aprovacao legal ou de compliance;
- quando o conteudo depende de informacao que nao pode aparecer no prompt.

## Boas praticas

- gere a partir do codigo real;
- inclua comandos reproduziveis;
- use exemplos pequenos e validos;
- mantenha a linguagem coerente com o publico.

## Resumo

Claude acelera a escrita, mas a qualidade da documentacao depende de revisao, contexto e alinhamento com o codigo.
