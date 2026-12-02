# GitHub Copilot Fundamentals — LAB 001

## Apresentação

Este repositório é um laboratório prático para aprender Git, GitHub e Markdown com apoio do GitHub Copilot. O conteúdo é voltado a iniciantes e prioriza operações essenciais feitas com clareza e segurança.

## Objetivos do projeto

- Aprender comandos básicos do Git e do GitHub CLI.
- Entender como organizar arquivos, branches e worktrees.
- Comparar operações manuais com operações assistidas pelo Copilot.
- Desenvolver autonomia para revisar e executar operações com supervisão humana.

## Tecnologias utilizadas

- **Git:** controle de versões.
- **GitHub:** hospedagem e colaboração em repositórios.
- **GitHub CLI (`gh`):** interação com o GitHub pelo terminal.
- **PowerShell:** execução de comandos no Windows.
- **Markdown:** escrita e formatação desta documentação.
- **GitHub Copilot:** apoio para explicar, revisar e executar tarefas autorizadas.

## Operações realizadas até o momento

O laboratório aborda a verificação da instalação do Git, a criação e navegação entre diretórios, a clonagem de repositórios, a criação de branches e a consulta da situação e dos arquivos rastreados pelo Git. Também apresenta conceitos de autenticação, hooks, confiança no repositório e worktrees.

Os comandos e suas alternativas estão reunidos na tabela da seção **Conhecimentos adquiridos**. A tabela compara formas de executar as operações; ela não significa que todos os comandos tenham sido executados neste repositório.

## Conhecimentos adquiridos

### Execução manual e assistência do Copilot

Na execução manual, a pessoa digita e executa o comando no terminal. Com o Copilot, é possível pedir uma explicação ou ajuda para formular a operação; antes de executar, a pessoa deve conferir o comando, o diretório e os efeitos esperados. O Copilot não substitui a decisão humana.

| Operação | DIO — Execução manual | Copilot — Execução assistida |
|---|---|---|
| Verificar a versão do Git | `git --version` | Pedir ao Copilot que explique ou execute `git --version` após confirmar a solicitação |
| Criar diretório | No Bash: `mkdir -p nome-da-pasta` | No PowerShell: `New-Item -ItemType Directory -Path nome-da-pasta` |
| Clonar repositório | `git clone URL` | Pedir ajuda para conferir o endereço e executar `git clone URL` |
| Executar comando em outro diretório | Entrar com `cd caminho` e executar o comando | Usar `git -C caminho comando`, por exemplo, `git -C caminho status` |
| Criar e mudar para uma branch | `git checkout -b nome-da-branch` | `git switch -c nome-da-branch` |
| Consultar o estado do repositório | `git status` | `git status --short --branch`, uma visualização resumida com a branch atual |

### Conceitos importantes

- **GitHub CLI (`gh`):** ferramenta de linha de comando para trabalhar com recursos do GitHub, como repositórios e pull requests. Os comandos Git continuam sendo usados para operações locais de versionamento.
- **Autenticação:** confirma a identidade usada para acessar o GitHub. No GitHub CLI, `gh auth login` inicia o processo de autenticação. Nunca compartilhe ou registre senhas, tokens ou chaves.
- **`gh repo create`:** cria um repositório no GitHub pela linha de comando.
- **`gh auth status`:** mostra se o GitHub CLI está autenticado e qual conta está em uso.
- **`gh api user --jq .login`:** consulta a API do GitHub e exibe o nome de usuário da conta autenticada.
- **Git Hooks:** scripts que o Git pode executar em momentos específicos, como antes de um commit. Revise sua origem e conteúdo antes de permitir que sejam executados.
- **Repository Trust (confiança no repositório):** decisão sobre confiar no conteúdo e nos comandos de um repositório. Se o aplicativo apresentar um cartão de confiança, leia as informações e escolha conscientemente; confie apenas em repositórios conhecidos e revisados.
- **Inspeção preventiva antes da autorização de Repository Trust:** a inspeção identificou somente `README.md` como arquivo rastreado, não identificou scripts nem configurações locais de agentes e encontrou apenas hooks de exemplo com a extensão `.sample`. Essa inspeção não abrangeu configurações globais nem configurações do sistema.
- **`git ls-files`:** lista os arquivos que o Git já rastreia no repositório. Não é uma listagem de todos os arquivos não rastreados do diretório.
- **`core.hooksPath`:** configuração do Git que indica o diretório de hooks usado. Consulte seu valor com `git config --get core.hooksPath`; se não houver configuração explícita, o Git usa o diretório padrão de hooks do repositório.
- **New worktree:** cria uma área de trabalho adicional ligada ao mesmo repositório, geralmente para trabalhar em outra branch sem trocar a branch da área atual.
- **Current checkout:** área de trabalho e branch atualmente abertas. Antes de executar comandos, confira se está no checkout correto.
- **Princípio do menor privilégio:** conceda apenas o acesso necessário para a tarefa e somente a repositórios e recursos autorizados.

## Metodologia de aprendizagem e supervisão humana

O aprendizado é incremental: entender o objetivo, observar o comando, executá-lo no contexto correto e conferir o resultado. O Copilot pode explicar comandos e apoiar tarefas, mas a pessoa deve revisar o que será executado e verificar as alterações produzidas. A aprovação humana é especialmente importante para operações que modificam arquivos, branches, configurações ou dados remotos.

## Boas práticas de segurança

- Confirme o repositório, o diretório, a branch e o estado do Git antes de agir.
- Trabalhe somente em projetos autorizados e conceda o menor privilégio necessário.
- Revise comandos sugeridos e scripts de Git Hooks antes de executá-los.
- Trate solicitações de Repository Trust com atenção; não confie automaticamente em conteúdo desconhecido.
- Proteja credenciais: não as inclua no README, em commits, logs ou mensagens.
- Prefira dados fictícios ou públicos autorizados nos exercícios.
- Confira o diff e o estado final depois de qualquer alteração.
