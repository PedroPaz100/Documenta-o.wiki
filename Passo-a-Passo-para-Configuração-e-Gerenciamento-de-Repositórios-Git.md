# 1. Criar um Repositório Local

* Navegue até o diretório onde deseja criar o repositório. Se ainda não tiver um diretório, crie um novo.
**Comandos:**
* `mkdir nome-do-projeto` (Cria a pasta)
* `cd nome-do-projeto` (Entra na pasta)

* **Inicialize o Git:**
Se você já tem uma pasta com arquivos que deseja enviar para o Git:
1. No Windows, abra o Explorador de Arquivos e navegue até a pasta desejada.
2. Clique com o botão direito na pasta e selecione **"Abrir com Git Bash"**.
3. No Git Bash, execute o comando: `git init`

> Esse comando cria um novo repositório Git vazio no diretório atual, criando uma pasta oculta chamada `.git` que contém todos os arquivos de configuração.

---

# 2. Clonar um Repositório Remoto

Quando você ainda não tem o repositório em sua máquina local, use o comando `clone`. Ele copia todo o projeto e o histórico de versões do servidor para o seu computador.

**Comando:** `git clone <URL-do-repositório>`

---

# 3. Gerenciar o Repositório Remoto (GitHub)

### 3.1. Criar o Repositório no Servidor
1. Acesse o GitHub e clique em **"New"**.
2. Preencha o **Repository Name** e a descrição.
3. Escolha entre **Public** ou **Private**.
4. **Importante:** Deixe "Initialize this repository with a README" **desmarcado** se você já iniciou o repositório localmente para evitar conflitos.

### 3.2. Configurar Chave SSH
Para conectar com segurança sem precisar de senha toda vez:

1. **Gerar chave:** No Git Bash, use:
   `ssh-keygen -t ed25519 -C "seu_email@exemplo.com"`
2. **Localização:** Pressione Enter para salvar no local padrão (`~/.ssh/id_ed25519`).
3. **Cadastrar:** * Copie o conteúdo do arquivo `.pub` gerado.
   * No GitHub, vá em **Settings > SSH and GPG keys > New SSH key** e cole o conteúdo.

### 3.3. Conectar Local ao Remoto
Adicione a URL SSH do seu repositório ao seu Git local:
**Comando:** `git remote add origin git@github.com:usuario/nome-do-repositorio.git`

* Para verificar se funcionou: `git remote -v`

---

# 4. Adicionar e Registrar Arquivos

### 4.1. Adicionar ao Índice (Stage)
Prepara os arquivos para o salvamento.
**Comando:** `git add .` (O ponto adiciona todos os arquivos do diretório atual).

### 4.2. Fazer o Commit
Cria um ponto de salvamento no histórico com uma mensagem descritiva.
**Comando:** `git commit -m "Mensagem descrevendo as mudanças"`

---

# 5. Passo a Passo do PUSH (Enviar Alterações)

O comando `push` envia seus commits locais para o servidor remoto.

**Como fazer:**
1. **Primeiro Push:** Para vincular a branch local à remota pela primeira vez:
   `git push -u origin main`
2. **Push Padrão:** Após a primeira configuração, use apenas:
   `git push origin main`

> **Dica:** Certifique-se de que seu código está compilando e sem erros antes de realizar o push para não quebrar o projeto para outros colaboradores.

---

# 6. Sincronização (PULL)

O `git pull` busca as alterações no servidor e as integra ao seu código local. É uma combinação de `git fetch` + `git merge`.

**Comando:** `git pull origin main`

**Por que usar:**
* **Sincronização:** Mantém seu código igual ao dos outros colaboradores.
* **Evitar Conflitos:** Ao puxar as alterações antes de fazer seus próprios commits, você resolve divergências de código de forma muito mais simples.

---
*Última atualização: Abril de 2026*