#Processos Git e GitHub

Este guia descreve os padrões e comandos para criação, configuração e sincronização de repositórios.

---

## 1. Criar um Repositório Local

- Navegue até o diretório onde deseja criar o repositório.

**Comandos:**
- `mkdir nome-do-projeto` (Cria a pasta)
- `cd nome-do-projeto` (Entra na pasta)

### Inicializar o Git

Se você já tem uma pasta com arquivos:

1. No Windows, abra o Explorador de Arquivos e navegue até a pasta.
2. Clique com o botão direito e selecione **"Abrir com Git Bash"**.
3. No Git Bash, execute: `git init`

> Esse comando cria a pasta oculta `.git`, que contém todos os arquivos de configuração do repositório.

---

## 2. Clonar um Repositório Remoto

Se o projeto já existe no servidor, use o comando para copiar todo o histórico para sua máquina:

**Comando:** `git clone <URL-do-repositório>`

---

## 3. Criar e Conectar Repositório Remoto

### 3.1. Criar no GitHub

1. Acesse o GitHub e clique em **"New"**.
2. Defina o **Repository Name** e visibilidade.
3. **Atenção:** Deixe "Initialize this repository with a README" **desmarcado** se você já iniciou o repositório localmente.

### 3.2. Configurar Chave SSH

O SSH permite conexão segura sem pedir senha constantemente.

1. **Gerar Chave:** No Git Bash, use:
   `ssh-keygen -t ed25519 -C "seu_email@example.com"`
2. **Salvar:** Pressione Enter para o local padrão (`~/.ssh/id_ed25519`).
3. **Cadastrar no GitHub:**
   - Use o comando `cat ~/.ssh/id_ed25519.pub` para exibir a chave.
   - Copie o texto e cole em: **Settings > SSH and GPG keys > New SSH key**.

### 3.3. Conectar Local ao Remoto

Adicione a URL SSH ao seu projeto local:

**Comando:** `git remote add origin git@github.com:usuario/nome-do-repositorio.git`

- Verificar conexão: `git remote -v`

---

## 4. Fluxo de Trabalho: Adicionar e Commitar

1. **Adicionar arquivos (Staging):**
   `git add .` (Adiciona todas as mudanças do diretório atual).
2. **Registrar mudanças (Commit):**
   `git commit -m "Mensagem descrevendo as alterações"`

---

## 5. Sincronização: Pull vs Push

Aqui reside a diferença fundamental na direção dos dados:

### 5.1. O que é o PULL (Receber)

O `git pull` busca as alterações no servidor e as mescla no seu código local.

- **Comando:** `git pull origin main`
- **Por que usar:** Sincroniza seu trabalho com o de outros colaboradores e evita conflitos antes de você enviar suas próprias mudanças.

### 5.2. O que é o PUSH (Enviar)

O `git push` envia seus commits locais para o servidor remoto.

- **Primeiro envio:** `git push -u origin main` (Vincula as branches).
- **Envios seguintes:** `git push origin main`
- **Por que usar:** Torna suas alterações visíveis para a equipe e atualiza o servidor oficial.

| Comando | Direção | Objetivo |
| :--- | :--- | :--- |
| **Pull** | Remoto ➔ Local | Atualizar sua máquina com o que há de novo no servidor. |
| **Push** | Local ➔ Remoto | Enviar suas melhorias prontas para o servidor. |

---

## 6. Resumo de Comandos Úteis

- `git status`: Verifica o estado atual dos arquivos.
- `git log`: Visualiza o histórico de commits.
- `git branch`: Lista as branches existentes.

---

# 7. Desfazendo Alterações: Reset e Revert

No Git, existem duas formas principais de desfazer mudanças. A escolha depende se você quer "apagar" o histórico (Reset) ou "criar um novo histórico" que desfaz o anterior (Revert).

---

## 7.1. Git Reset

O `git reset` é usado para mover o ponteiro da branch atual para um commit específico. Ele é ideal para desfazer erros **locais** que ainda não foram enviados ao servidor.

### Os 3 Modos do Reset:

| Modo | O que faz? | Quando usar? |
| :--- | :--- | :--- |
| **--soft** | Mantém os arquivos e as alterações no *Staging* (prontos para commit). | Para corrigir a mensagem do último commit ou agrupar commits. |
| **--mixed** | Mantém os arquivos, mas os tira do *Staging*. (Padrão) | Para refazer o `git add` de forma diferente. |
| **--hard** | **Apaga tudo:** limpa o índice e a árvore de trabalho. | Para descartar commits ruins permanentemente. |

### Comandos Comuns:

- **Desfazer o último commit mantendo os arquivos:**
  `git reset --soft HEAD^`
- **Desfazer um `git add` por engano (unstage):**
  `git reset <arquivo>`
- **Voltar ao estado original do último commit (Limpeza total):**
  `git reset --hard HEAD`

> [!CAUTION]
> **ATENÇÃO:** O comando `git reset --hard` é destrutivo. Qualquer alteração não salva em arquivos rastreados será perdida permanentemente. **Não use Reset em commits que já foram enviados (Push) para repositórios compartilhados.**

---

## 7.2. Git Revert

Diferente do reset, o `revert` cria um **novo commit** que faz exatamente o inverso do commit que você quer desfazer.

**Comando:** `git revert <hash-do-commit>`

**Vantagens do Revert:**

1. **Segurança:** Não apaga o histórico. Se você desfizer algo errado, o erro original ainda estará registrado para consulta.
2. **Colaboração:** É a única forma segura de desfazer algo que já foi feito **Push**, pois não quebra o histórico para os outros desenvolvedores.

---

## 7.3. Principais Diferenças e Quando Usar

| Característica | Git Reset | Git Revert |
| :--- | :--- | :--- |
| **Uso Principal** | Limpeza de erros locais. | Correção de erros já publicados. |
| **Histórico** | Altera/Apaga o histórico. | Adiciona um novo commit ao histórico. |
| **Risco** | Alto (pode perder código com `--hard`). | Baixo (apenas cria um commit inverso). |

### Resumo de Atenção:

- **Cenário A:** Você fez um commit local, percebeu que errou a senha ou esqueceu um arquivo.
  👉 **Solução:** `git reset --soft` ou `git commit --amend`.
- **Cenário B:** Você enviou um código para o servidor e descobriu que ele quebrou a produção.
  👉 **Solução:** `git revert <commit>`, seguido de `git push`.

---

## 7.4. Exemplos Práticos

### Dividir um commit grande em vários pequenos:

1. Volte o histórico sem alterar seus arquivos: `git reset HEAD^`
2. Adicione apenas uma parte: `git add -p`
3. Faça o primeiro commit: `git commit -m "Parte 1"`
4. Repita para o restante.

### Abortar um Pull com conflitos:

Se você fez um `git pull` e vieram muitos conflitos que você não pode resolver agora:

`git reset --hard ORIG_HEAD`

---

# 8. Alterando o Último Commit (Amend)

O comando `git commit --amend` é utilizado para modificar o commit mais recente. Ele é extremamente útil quando você acabou de salvar uma alteração e percebeu que esqueceu de um arquivo ou digitou a mensagem errada.

---

## 8.1. Quando usar o Amend?

### Cenário 1: Corrigir apenas a mensagem do commit

Se você fez o commit, mas errou a digitação ou quer melhorar o texto:

**Comando:** `git commit --amend -m "Nova mensagem corrigida"`

### Cenário 2: Adicionar um arquivo esquecido

Se você fez o commit e esqueceu de dar `git add` em um arquivo:

1. Adicione o arquivo faltante: `git add arquivo-esquecido.txt`
2. Execute o amend: `git commit --amend --no-edit`

*(O `--no-edit` mantém a mensagem original do commit).*

---

## 8.2. Como o Amend funciona internamente?

O Git não "edita" o commit antigo. Ele cria um **novo commit** com as correções e substitui o anterior no histórico. Por isso, o identificador (Hash) do commit irá mudar.

---

## 8.3. Cuidados Importantes e Atenção

> [!WARNING]
> **REGRA DE OURO:** Só utilize o `--amend` em commits **locais**.
>
> Se você já realizou o **Push** do commit para o servidor:
> 1. **Não use o amend.** Isso alterará o histórico e causará conflitos para outros desenvolvedores que baixarem o código.
> 2. Se for absolutamente necessário alterar um commit que já subiu, você terá que usar um `git push --force`, o que é altamente desaconselhável em ambientes de equipe.

---

## 8.4. Diferença entre Reset Soft e Amend

| Situação | Use Amend | Use Reset --soft |
| :--- | :--- | :--- |
| **Pequeno ajuste** | Para correções rápidas no último commit. | - |
| **Múltiplos commits** | - | Para desfazer os últimos 2 ou 3 commits e refazer tudo em um só. |
| **Mudança de mensagem** | Forma mais rápida e direta. | Exige um novo commit manual após o reset. |

---

# 9. Ignorando Arquivos (.gitignore)

O arquivo `.gitignore` diz ao Git quais arquivos ou pastas ele deve ignorar completamente. Isso evita que arquivos desnecessários ocupem espaço ou que informações sensíveis (como senhas e chaves de API) sejam expostas.

---

## 9.1. Como criar e configurar

1. Na raiz do seu projeto, crie um arquivo chamado exatamente `.gitignore`.
2. Abra o arquivo em um editor de texto e liste os nomes dos arquivos ou pastas que deseja ignorar.

### Exemplo de um arquivo `.gitignore` comum:

```text
# Pastas de dependências (muito pesadas)
node_modules/
dist/
bin/

# Arquivos de configuração do sistema ou IDE
.vscode/
.idea/
thumbs.db
.DS_Store

# Arquivos de log e temporários
*.log
npm-debug.log*

# Arquivos de ambiente e sensíveis (SENHAS)
.env
config/database.yml
```

---

## 9.2. Regras de Sintaxe

- `nome-do-arquivo.txt`: Ignora um arquivo específico.
- `nome-da-pasta/`: Ignora uma pasta inteira e tudo dentro dela.
- `*.log`: Ignora todos os arquivos que terminam com a extensão `.log`.
- `!importante.log`: A exclamação serve para criar uma exceção (não ignorar este arquivo, mesmo que a regra acima diga para ignorar).

---

## 9.3. "Meu arquivo continua aparecendo, e agora?"

Se você adicionar um arquivo ao `.gitignore` depois de já ter feito o commit dele, o Git continuará rastreando o arquivo. Para resolver isso, você precisa removê-lo do índice (cache), mas mantê-lo na sua máquina:

Comando para remover do rastreamento:

```bash
git rm -r --cached nome-do-arquivo-ou-pasta
```

Depois, faça um commit para registrar essa remoção:

```bash
git add .
git commit -m "chore: remover arquivos ignorados do rastreamento"
```

---

## 9.4. Dica: Geradores automáticos

Existem sites que geram o arquivo `.gitignore` ideal para o seu tipo de projeto (Angular, Java, Node, etc.):

- [gitignore.io](https://www.gitignore.io)

---

*Última atualização: 08/04/2026*