# GitHub Copilot Fundamentals — LAB 001

## Apresentação

Este laboratório prático apresenta fundamentos de Git, GitHub e Markdown com apoio do GitHub Copilot. O material é independente de plataformas de ensino, voltado a iniciantes e baseado nas atividades e resultados registrados neste repositório.

## Objetivos

- Aprender o fluxo básico de alterações, branches e Pull Requests.
- Entender a diferença entre executar comandos manualmente e receber assistência do Copilot.
- Revisar cada operação e manter a supervisão humana.
- Praticar documentação clara e boas práticas de segurança.

## Tecnologias utilizadas

- **Git:** controle de versões.
- **GitHub:** hospedagem do repositório e colaboração por Pull Requests.
- **GitHub CLI (`gh`):** interação com recursos do GitHub pelo terminal.
- **PowerShell:** shell e ambiente de execução de comandos usado nas operações locais deste laboratório.
- **Markdown:** formato deste README.
- **GitHub Copilot:** assistência para explicar, revisar e apoiar tarefas autorizadas.

## Resultados do laboratório

As dez etapas principais foram concluídas:

1. Verificação das ferramentas e confirmação da autenticação ativa do GitHub CLI.
2. Criação do repositório público.
3. Clonagem do repositório para o ambiente local.
4. Criação da branch de desenvolvimento `feat/profile-readme`.
5. Desenvolvimento do README do laboratório.
6. Revisão das alterações antes de prepará-las.
7. Uso da staging area e criação do commit de documentação.
8. Publicação da branch no remoto.
9. Criação e verificação do Pull Request.
10. Incorporação do Pull Request por merge commit.

### Marcos registrados

- Pull Request [#1](https://github.com/joseflaviosantana/github-copilot-fundamentals-01/pull/1) incorporado com sucesso.
- Commit original: `769a1e84d050ddfe1258d2a0f66fde6843f64817`.
- Merge commit: `e34ecd5732f3f81889aacdb1981ee51427f57663`.
- A coautoria do GitHub Copilot foi preservada no commit original.
- A branch de desenvolvimento `feat/profile-readme` foi preservada.
- A branch local `main` foi sincronizada com `origin/main` por fast-forward: zero commits à frente e zero atrás.
- `gh pr checks` não reportou verificações; portanto, o laboratório não afirma que testes automatizados foram aprovados.

## Conhecimentos adquiridos

### Execução manual e assistência com GitHub Copilot

Os comandos Git são os mesmos com ou sem assistência. O Copilot pode explicar a sintaxe, ajudar a escolher uma alternativa e revisar o plano; a pessoa confere o diretório e os efeitos antes de executar.

| Operação | Execução manual | Execução assistida com GitHub Copilot |
|---|---|---|
| Verificar o Git | `git --version` | Pedir uma explicação e conferir o resultado do mesmo comando |
| Criar diretório | Bash: `mkdir -p nome-da-pasta`; PowerShell: `New-Item -ItemType Directory -Path nome-da-pasta` | Pedir ajuda para escolher o comando correspondente ao terminal usado |
| Clonar repositório | `git clone URL` | Pedir ajuda para revisar o endereço e entender o comando antes de executá-lo |
| Usar outro diretório | `cd caminho` e depois executar o comando; ou `git -C caminho status` | Pedir ajuda para comparar as alternativas e usar o mesmo comando Git |
| Criar uma branch | `git checkout -b nome-da-branch` ou `git switch -c nome-da-branch` | Pedir a explicação das alternativas; ambas são comandos Git comuns |
| Conferir estado e diferenças | `git status --short --branch`, `git diff` e opções de revisão | Pedir ajuda para interpretar a saída; validar os arquivos e o diff no terminal |
| Preparar e registrar uma alteração | `git add README.md` e `git commit -m "docs: ..."` | Pedir apoio para revisar o escopo e a mensagem; confirmar antes de executar |
| Publicar alterações | `git push -u origin nome-da-branch` | Pedir uma explicação do remoto e da branch de destino antes de executar |
| Criar repositório | Interface gráfica do GitHub ou `gh repo create` | Ajudar a preparar nome e opções, pedir confirmação antes da criação autorizada e conferir o resultado |
| Criar Pull Request | Interface gráfica do GitHub ou `gh pr create` | Ajudar a revisar título, descrição e branches, executar somente com autorização e verificar o PR criado |
| Consultar Pull Request | Interface gráfica ou `gh pr view` | Consultar o estado e resumir os dados retornados, conferindo-os com o PR |
| Incorporar Pull Request | Interface gráfica ou `gh pr merge` | Ajudar a conferir as condições, executar somente com autorização e verificar estado e commit resultantes |

### Comandos efetivamente praticados

“Praticado” indica que o comando foi executado durante as atividades registradas neste laboratório. As variações listadas como estudadas foram explicadas, mas não são apresentadas como execuções realizadas.

#### Versionamento e revisão

- **Praticados:** `git add README.md`, `git diff -- README.md`, `git diff --stat`, `git diff --check`, `git diff --cached --stat`, `git diff --cached --check`, `git status --short --branch` e `git ls-files`.
- **Estudado, sem execução isolada registrada:** `git diff --cached`, usado para visualizar o conteúdo preparado na staging area.
- `git ls-files` lista os arquivos rastreados e foi utilizado na inspeção preventiva do repositório.
- A **staging area** guarda as alterações selecionadas para o próximo commit. O primeiro caractere de `git status --short` representa o estado preparado; o segundo, o estado no diretório de trabalho. `M  README.md` indica alteração preparada; ` M README.md`, alteração ainda não preparada.

#### Commits e histórico

- **Praticados:** `git commit -m`, `git log -1 --oneline`, `git show --stat HEAD`, `git rev-parse HEAD` e `git rev-parse --show-toplevel`.
- **`docs`** identifica documentação; **`feat`**, uma funcionalidade; **`fix`**, uma correção. A mensagem registrada neste laboratório usou `docs`; `feat` e `fix` foram estudados como convenções.
- O trailer `Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>` registra a coautoria do Copilot e foi preservado no commit original.

#### Repositórios remotos e sincronização

- **Praticados:** `git remote -v`, `git push -u origin feat/profile-readme`, `git ls-remote --heads origin feat/profile-readme`, `git fetch origin`, `git switch main`, `git pull --ff-only origin main` e `git rev-list --left-right --count main...origin/main`.
- `git remote -v` exibe os endereços de fetch e push. `git push -u` publica a branch e configura seu vínculo de acompanhamento remoto. `git ls-remote` consulta as referências existentes no servidor.
- `git fetch origin` atualiza as referências remotas locais sem integrar mudanças à branch atual. `git pull --ff-only origin main` atualiza `main` somente se for possível avançar seu ponteiro sem criar um commit de merge local.
- Um **fast-forward** avança a branch local quando ela não tem commits próprios divergentes. A integração do Pull Request atualizou a `main` remota; o `pull --ff-only` sincronizou depois a `main` local com essa atualização.
- Em `git rev-list --left-right --count main...origin/main`, o primeiro número representa commits somente locais e o segundo, commits somente remotos. Após a sincronização, o resultado foi `0 0`.

#### Pull Requests e colaboração

- **Praticados:** `gh pr list`, `gh pr create`, `gh pr view`, `gh pr checks` e `gh pr merge`.
- `gh pr checks` retornou “no checks reported”; isso não significa que testes automatizados passaram.
- O método utilizado foi **merge commit**, que registra a integração em um novo commit com os commits das branches como pais (*parent commits*). O commit original do laboratório é um dos pais do merge commit.
- **Squash** reúne as alterações em um único commit; **rebase** reaplica commits sobre outra base. Foram estudados, mas não utilizados neste Pull Request.
- `--match-head-commit <SHA>` protege a operação: o merge só prossegue se a referência da branch de origem ainda corresponder ao commit revisado.

#### API do GitHub

- **Praticados:** `gh api`, `--jq` e uma consulta explicitamente feita com `-X GET`.
- Também foram praticados `gh repo create` e `gh api user --jq .login`. A consulta do usuário confirmou a conta autenticada e, na etapa inicial, foi confirmada a autenticação ativa do GitHub CLI.
- `gh api` acessa a API do GitHub. **GET** consulta dados; **POST** envia dados para criar ou alterar recursos. No GitHub CLI, a inclusão de parâmetros com `-f` pode fazer o método padrão ser POST. Para uma consulta GET com parâmetros, especifique `-X GET`.
- Na consulta do README, uma chamada com `-f ref=main` sem método explícito retornou HTTP 404. Repetir a consulta com `-X GET` e o mesmo parâmetro retornou `README.md`.
- `--jq` filtra campos do JSON retornado, por exemplo, para exibir um caminho ou um identificador. O filtro organiza a resposta; ele não altera o recurso consultado.

### Outros conceitos estudados

- **`gh auth status` (estudado, não executado):** informa o estado da autenticação do GitHub CLI. A autenticação ativa foi confirmada por `gh api user --jq .login`; não há registro de execução de `gh auth status`.
- **Git Hooks:** scripts acionados por eventos do Git. Revise a origem e o conteúdo antes de permitir sua execução.
- **`core.hooksPath`:** configuração que indica o diretório de hooks usado pelo Git.
- **Repository Trust:** decisão de confiar no conteúdo de um repositório. Antes da autorização de confiança, a inspeção preventiva identificou somente `README.md` como arquivo rastreado, não identificou scripts nem configurações locais de agentes e encontrou apenas hooks de exemplo `.sample`. A inspeção não abrangeu configurações globais nem do sistema.
- **New worktree:** área de trabalho adicional ligada ao mesmo repositório, útil para trabalhar em outra branch sem trocar a branch atual.
- **Current checkout:** diretório e branch em uso; confirme ambos antes de executar comandos.
- **Princípio do menor privilégio:** conceda apenas o acesso necessário à tarefa e aos recursos autorizados.

## Metodologia de aprendizagem e supervisão humana

O aprendizado é progressivo: entender o objetivo, estudar o comando, revisar seu escopo, executá-lo quando autorizado e conferir o resultado. O Copilot apoia a compreensão e a revisão, mas não substitui a decisão humana. Comandos e resultados são classificados como praticados somente quando há execução registrada; exemplos e conceitos estudados não são apresentados como resultados.

## Boas práticas de segurança

- Confirme o repositório, a branch e o estado dos arquivos antes de agir.
- Trabalhe apenas em projetos autorizados e aplique o princípio do menor privilégio.
- Revise comandos sugeridos, alterações e Git Hooks antes de executá-los.
- Avalie o Repository Trust com cuidado. A inspeção preventiva descrita acima foi limitada ao repositório; configurações globais e do sistema não foram verificadas.
- Nunca inclua senhas, tokens, chaves ou outros dados privados no README, em commits ou logs.
- Use dados fictícios ou públicos autorizados.
- Confira o diff e o estado final do repositório após as alterações.
