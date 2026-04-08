# Manual de Processos Git e GitHub

Este guia descreve os padrões e comandos para criação, configuração e sincronização de repositórios.

---

## 1. Criar um Repositório Local

* Navegue até o diretório onde deseja criar o repositório.
**Comandos:**
* `mkdir nome-do-projeto` (Cria a pasta)
* `cd nome-do-projeto` (Entra na pasta)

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
3. **Cadastrar no GitHub:** * Use o comando `cat ~/.ssh/id_ed25519.pub` para exibir a chave.
   * Copie o texto e cole em: **Settings > SSH and GPG keys > New SSH key**.

### 3.3. Conectar Local ao Remoto
Adicione a URL SSH ao seu projeto local:
**Comando:** `git remote add origin git@github.com:usuario/nome-do-repositorio.git`
* Verificar conexão: `git remote -v`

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
* **Comando:** `git pull origin main`
* **Por que usar:** Sincroniza seu trabalho com o de outros colaboradores e evita conflitos antes de você enviar suas próprias mudanças.

### 5.2. O que é o PUSH (Enviar)
O `git push` envia seus commits locais para o servidor remoto.
* **Primeiro envio:** `git push -u origin main` (Vincula as branches).
* **Envios seguintes:** `git push origin main`
* **Por que usar:** Torna suas alterações visíveis para a equipe e atualiza o servidor oficial.

| Comando | Direção | Objetivo |
| :--- | :--- | :--- |
| **Pull** | Remoto ➔ Local | Atualizar sua máquina com o que há de novo no servidor. |
| **Push** | Local ➔ Remoto | Enviar suas melhorias prontas para o servidor. |

---

## 6. Resumo de Comandos Úteis

* `git status`: Verifica o estado atual dos arquivos.
* `git log`: Visualiza o histórico de commits.
* `git branch`: Lista as branches existentes.

---
*Última atualização: 08/04/2026*