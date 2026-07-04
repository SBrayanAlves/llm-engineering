# Installation

## Introdução

A instalação correta do Claude Code define o ponto de partida do workflow. Se o ambiente estiver inconsistente, o restante do fluxo perde confiabilidade.

## Conceitos fundamentais

Claude Code pode ser usado em diferentes superfícies, mas o terminal continua sendo a forma mais direta de iniciar o trabalho e controlar a sessão. No Windows, a documentação oficial recomenda PowerShell para instalação nativa.

## Funcionamento interno

A instalação conecta o binário/cliente ao seu ambiente local, preparando autenticação, permissões e acesso ao repositório. Em Windows, o Git for Windows é recomendado quando você quer suporte ao shell Bash; caso contrário, o Claude Code pode usar PowerShell.

## Fluxo de funcionamento

1. Instale o cliente.
2. Autentique sua conta.
3. Abra um diretório de projeto.
4. Inicie `claude`.
5. Verifique se o ambiente reconhece o repositório e as permissões.

## Exemplos oficiais

### Windows PowerShell

```powershell
irm https://claude.ai/install.ps1 | iex
```

### macOS, Linux e WSL

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### WinGet

```powershell
winget install Anthropic.ClaudeCode
```

## Quando utilizar

- ao preparar um novo ambiente de desenvolvimento;
- ao configurar uma máquina de trabalho;
- ao padronizar setup de equipe;
- ao validar que a instalação está alinhada com a documentação oficial.

## Quando não utilizar

- em ambientes corporativos sem autorização para instalação nativa;
- em máquinas sem o nível mínimo de confiança para rodar uma ferramenta agente;
- quando a equipe precisa de uma imagem/container pré-configurado.

## Boas práticas

- prefira instalação nativa quando possível;
- confirme a autenticação antes de começar o trabalho real;
- documente versões e requisitos no repositório;
- recomende Git for Windows no Windows quando Bash for necessário.

## Resumo

A instalação não é só “baixar uma ferramenta”. Ela define shell, autenticação e capacidade de integração com o projeto.
