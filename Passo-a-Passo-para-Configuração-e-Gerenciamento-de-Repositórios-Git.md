# 1. Criar um Repositório Local.

* Navegue até o diretório onde deseja criar o repositório. Se ainda não tiver um diretório, crie um novo.
Comandos:
   * mkdir nome-do-projeto(Cria o repositório)
   * cd nome-do-projeto
* Inicialize um novo repositório Git.
Se você já tem uma pasta com arquivos que deseja enviar para o Git, siga estes passos:
  * No Windows, abra o Explorador de Arquivos e navegue até a pasta desejada.
  * Clique com o botão direito na pasta e selecione "Abrir com Git Bash".
  * No Git Bash, execute o seguinte **comando:git init**  

Esse comando cria um novo repositório Git vazio no diretório atual, criando uma pasta oculta chamada .git que contém todos os arquivos de configuração do repositório.

# 2. Clonar um Repositório Remoto.

Quando você ainda não tem o repositório em sua máquina local, você deve usar o comando git clone. Esse comando copia todo o projeto e seu histórico de versões do repositório remoto para o seu ambiente local.  
**Comando: git clone <URL-do-repositório>.**

Após clonar, você terá uma cópia local do repositório, incluindo todos os arquivos e histórico de commits.

# 1.Criar um Repositório Remoto.  
Para criar um repositório remoto, você precisará usar uma plataforma de hospedagem de código, como GitHub, GitLab ou Bitbucket. Vamos usar o GitHub como exemplo:  
  1. Acesse sua conta no GitHub e vá para a página principal.  
  2. Clique no botão "New" (ou "Novo") para criar um novo repositório.  
  3. Preencha as informações do repositório:
     * Repository Name: Nome do seu repositório.  
     * Description: (Opcional) Descrição do repositório.  
     * Public/Private: Se o repositório será público ou privado.  
     * Initialize this repository with a README: (Deixe desmarcado se você já inicializou um repositório localmente, para evitar conflitos.)
     * Clique em "Create repository".   

# 2.Conectar o Repositório Local ao Repositório Remoto.  
Após criar um repositório remoto, você precisa conectar seu repositório local a ele. Além de usar HTTPS, você também pode usar o protocolo SSH para uma comunicação mais segura. O SSH (Secure Shell) permite que você se conecte ao GitHub e a outros servidores com segurança e autenticação.  
Para configurar o SSH, siga estas etapas:  
 ## Criar chave ssh
  1. Abra o Git Bash.
  * comando:ssh-keygen -t ed25519 -C "your_email@example.com"(Substitua "your_email@example.com" pelo seu endereço de e-mail do GitHub:)
  * Observação:
    * Se você estiver usando um sistema mais antigo que não suporta o algoritmo Ed25519, você pode usar RSA:  
    * **comando:ssh-keygen -t rsa -b 4096 -C "your_email@example.com" ** 
  2. Escolha do diretório  
  * Quando solicitado para "Enter file in which to save the key", você pode pressionar Enter para aceitar o local padrão, que normalmente é:  
    * Windows: /c/Users/SeuNome/.ssh/id_ed25519 ou /c/Users/SeuNome/.ssh/id_rsa  
    * Linux/macOS: /home/SeuNome/.ssh/id_ed25519 ou /home/SeuNome/.ssh/id_rsa  
  Isso criará uma chave pública e uma chave privada na pasta .ssh do seu diretório home.
  3. Se solicitado, digite uma senha para a chave (opcional).
  4. Verifique se a chave foi criada corretamente  
    * Navegue até o diretório onde a chave foi salva e verifique a presença dos arquivos:  
      * Chave Privada: id_ed25519 ou id_rsa  
      * Chave Pública: id_ed25519.pub ou id_rsa.pub  
  5. Cadastrar a Chave SSH no GitHub  
     * Abra o arquivo da chave pública (id_ed25519.pub ou id_rsa.pub) em um editor de texto e copie seu conteúdo.   
     * No canto superior direito da tela, clique na sua foto de perfil e selecione "Settings" (Configurações).  
     * No menu à esquerda, clique em "SSH and GPG keys".  
     * Clique no botão "New SSH key" (Nova chave SSH).  
     * ê um nome descritivo para a chave no campo "Title" (Título).  
     * No campo "Key" (Chave), cole o conteúdo da chave pública que você copiou.  
     * Clique em "Add SSH key" (Adicionar chave SSH).  

Agora, sua chave SSH está configurada e associada à sua conta do GitHub.  
CONFIGURAR CHAVE SSH PARA O GITHUB:(https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
## Conectar o Repositório Local ao Repositório Remoto  
  ### 1. Adicione o repositório remoto usando a URL SSH. Copie a URL SSH do seu repositório no GitHub e adicione-a como remoto no seu repositório local.  
  **comando:Git remote add origin "git@github.com:usuario/nome-do-repositorio.git"(substituir pelo seu projeto) ** 
    * Para verificar se o repositório remoto foi adicionado corretamente, use:git remote -v(ste comando listará as URLs dos repositórios remotos configurados.)
 ### 2. Adicionar Arquivos ao Repositório.
Após inicializar um repositório Git, você precisa adicionar arquivos ao índice de rastreamento do Git antes de poder fazer um commit. O comando git add é usado para preparar os arquivos para o commit.  
**Comando:git add . ** 
* Descrição:  
  * git add é o comando utilizado para adicionar mudanças ao índice, ou seja, ao “staging area” do Git. O índice é uma área de preparação onde você coloca as alterações que deseja incluir no próximo commit.
  * . (ponto) após o git add significa "todos os arquivos e diretórios no diretório atual e seus subdiretórios". Esse comando adiciona todos os arquivos e alterações no diretório onde você está executando o comando, incluindo novos arquivos, arquivos modificados e arquivos excluídos (se você tiver removido arquivos).
* Observações:
  * Se você deseja adicionar apenas arquivos específicos ou um diretório específico, pode substituir o . pelo caminho dos arquivos ou diretórios desejados. Por exemplo, git add arquivo.txt ou git add pasta/.
  * Se você quiser remover arquivos do índice (caso tenha adicionado algo por engano), pode usar git reset para desfazer a adição antes de fazer o commit.
 ### 3.Faça o primeiro commit.
Após adicionar os arquivos ao índice com git add, o próximo passo é registrar essas mudanças no repositório Git usando o comando git commit. O commit é uma operação fundamental no Git que cria um ponto de salvamento no histórico do projeto. Cada commit inclui um conjunto de alterações, uma mensagem descritiva e informações sobre o autor e a data.  
**Comando:git commit -m "Mensagem descritiva sobre as mudanças". ** 
* Descrição:
  * git commit é o comando usado para criar um commit. Ele registra as alterações adicionadas ao índice (ou “staging area”) no repositório.
  * -m é uma opção que permite incluir uma mensagem diretamente no comando. A mensagem deve ser entre aspas e deve descrever brevemente as mudanças feitas. Essa mensagem é importante para manter um histórico claro e compreensível das alterações no projeto.  
* Observações:
  * Mensagens de Commit: É importante escrever mensagens de commit claras e informativas. Uma boa mensagem ajuda a entender o contexto das mudanças quando você ou outros membros da equipe revisam o histórico do projeto. É uma boa prática seguir um padrão, como começar com um resumo breve e, se necessário, adicionar mais detalhes após uma linha em branco.  
### 4.Passo a Passo do Push
### 5.PULL
1. Como funciona ogit pull
  * Quando você executa git pull, o Git verifica o repositório remoto vinculado para ver se há novos commits (ou seja, alterações) feitos por você ou por 
  outros colaboradores. Se houver, ele baixa essas alterações e as integra à sua filial atual.

* Por que usar o git pull(combina dois comandos: git fetche git merge)
   * Sincronização : Em projetos colaborativos, várias pessoas podem estar fazendo alterações ao mesmo tempo. Usando git pull, você garante que seu 
   repositório local seja sincronizado com o repositório remoto, evitando conflitos e integrando as contribuições de todos.

   * Evitar conflitos : Quando você puxa as alterações antes de fazer novos commits, fica mais fácil detectar e resolver conflitos (diferenças entre o 
   código local e o remoto) antes de enviar suas modificações.

   * Manter o histórico atualizado : Você também atualiza o histórico do projeto com compromissos e mudanças feitas por outros, o que facilita a 
   navegação no histórico de mudanças e o entendimento do progresso do projeto.  
**COMANDO:git pull origin main**
