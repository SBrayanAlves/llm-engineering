# IA Engineering

Este repositório e um caderno de estudo tecnico sobre IA generativa e uso profissional de Claude. O material foi modularizado para que cada arquivo trate um unico assunto com profundidade suficiente para estudo e consulta.

## Estrutura

### Fundamentos

Base conceitual de LLMs, tokens, contexto e parametros de geracao.

- [Fundamentos/LLMs.md](Fundamentos/LLMs.md)
- [Fundamentos/Tokens.md](Fundamentos/Tokens.md)
- [Fundamentos/Context_Window.md](Fundamentos/Context_Window.md)
- [Fundamentos/Context_Limit.md](Fundamentos/Context_Limit.md)
- [Fundamentos/Inference_Training.md](Fundamentos/Inference_Training.md)
- [Fundamentos/Temperature.md](Fundamentos/Temperature.md)
- [Fundamentos/Top-p.md](Fundamentos/Top-p.md)

### Engenharia de Prompt

Tecnicas de construcao de prompts e controle de saida.

- [Engenharia_De_Prompt/Zero_shot.md](Engenharia_De_Prompt/Zero_shot.md)
- [Engenharia_De_Prompt/One_shot.md](Engenharia_De_Prompt/One_shot.md)
- [Engenharia_De_Prompt/Few_shot.md](Engenharia_De_Prompt/Few_shot.md)
- [Engenharia_De_Prompt/Chain_of_thought.md](Engenharia_De_Prompt/Chain_of_thought.md)
- [Engenharia_De_Prompt/Primpt_Chaining.md](Engenharia_De_Prompt/Primpt_Chaining.md)
- [Engenharia_De_Prompt/Re_Prompts.md](Engenharia_De_Prompt/Re_Prompts.md)
- [Engenharia_De_Prompt/Delimiters.md](Engenharia_De_Prompt/Delimiters.md)
- [Engenharia_De_Prompt/Personas.md](Engenharia_De_Prompt/Personas.md)
- [Engenharia_De_Prompt/Templates.md](Engenharia_De_Prompt/Templates.md)
- [Engenharia_De_Prompt/Structs_Output.md](Engenharia_De_Prompt/Structs_Output.md)
- [Engenharia_De_Prompt/XML_Prompts.md](Engenharia_De_Prompt/XML_Prompts.md)

### Claude Code

Uso do Claude como agente no terminal e no fluxo de desenvolvimento.

- [Claude_Code/Workflow.md](Claude_Code/Workflow.md)
- [Claude_Code/installation.md](Claude_Code/installation.md)
- [Claude_Code/Commands.md](Claude_Code/Commands.md)
- [Claude_Code/Permissions.md](Claude_Code/Permissions.md)
- [Claude_Code/Plan.md](Claude_Code/Plan.md)
- [Claude_Code/Sessions.md](Claude_Code/Sessions.md)
- [Claude_Code/Git_Integration.md](Claude_Code/Git_Integration.md)
- [Claude_Code/Project_Refactoring.md](Claude_Code/Project_Refactoring.md)

### Claude API

Uso da API oficial, SDKs, streaming, tools, cache e saida estruturada.

- [Claude_API/API_Keys.md](Claude_API/API_Keys.md)
- [Claude_API/Messages_API.md](Claude_API/Messages_API.md)
- [Claude_API/Tool_Use.md](Claude_API/Tool_Use.md)
- [Claude_API/Function_Calling.md](Claude_API/Function_Calling.md)
- [Claude_API/JSON_Mode.md](Claude_API/JSON_Mode.md)
- [Claude_API/Prompt_Caching.md](Claude_API/Prompt_Caching.md)
- [Claude_API/Streaming.md](Claude_API/Streaming.md)
- [Claude_API/SDK_Python.md](Claude_API/SDK_Python.md)
- [Claude_API/SDK_TypeScript.md](Claude_API/SDK_TypeScript.md)
- [Claude_API/Costs.md](Claude_API/Costs.md)
- [Claude_API/Rate_Limits.md](Claude_API/Rate_Limits.md)

### Claude

Tópicos de engenharia de software, escrita tecnica, revisao e arquitetura com apoio de Claude.

- [Claude/ADR.md](Claude/ADR.md)
- [Claude/Code_Review.md](Claude/Code_Review.md)
- [Claude/Debug.md](Claude/Debug.md)
- [Claude/Document_Generation.md](Claude/Document_Generation.md)
- [Claude/Integration_Tests.md](Claude/Integration_Tests.md)
- [Claude/Pair_programming.md](Claude/Pair_programming.md)
- [Claude/PRD.md](Claude/PRD.md)
- [Claude/PRs_Analysis.md](Claude/PRs_Analysis.md)
- [Claude/Refactoring.md](Claude/Refactoring.md)
- [Claude/Requirements_Engineering.md](Claude/Requirements_Engineering.md)
- [Claude/Software_Architecture.md](Claude/Software_Architecture.md)
- [Claude/Tests.md](Claude/Tests.md)

## Como estudar

1. Comece por [Fundamentos/LLMs.md](Fundamentos/LLMs.md).
2. Avance para [Claude_API/Messages_API.md](Claude_API/Messages_API.md) e [Claude_Code/Workflow.md](Claude_Code/Workflow.md).
3. Depois estude os topicos especificos que mais aparecem no seu dia a dia.
4. Refaça os exemplos em Python ou TypeScript para fixar o fluxo.

## Objetivo do repositorio

O objetivo e servir como material de estudo tecnico para desenvolvedores que querem usar Claude com criterio arquitetural, boa pratica de prompt e integracao profissional em backend.
