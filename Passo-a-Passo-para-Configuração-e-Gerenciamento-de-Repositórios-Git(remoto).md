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
    * comando:ssh-keygen -t rsa -b 4096 -C "your_email@example.com"  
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
  1. Adicione o repositório remoto usando a URL SSH. Copie a URL SSH do seu repositório no GitHub e adicione-a como remoto no seu repositório local.  
  comando:Git remote add origin git@github.com:usuario/nome-do-repositorio.git  
    * Para verificar se o repositório remoto foi adicionado corretamente, use:git remote -v(ste comando listará as URLs dos repositórios remotos configurados.)



