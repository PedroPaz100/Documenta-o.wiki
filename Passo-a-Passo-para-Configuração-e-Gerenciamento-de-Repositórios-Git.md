Este guia centraliza os comandos e fluxos de trabalho para gestão de repositórios, desde a criação local até a sincronização com servidores remotos.

1. Configuração de Repositório
1.1. Criar um Repositório Local
Utilize este fluxo para iniciar um projeto do zero em sua máquina.

Via Terminal:

Bash
mkdir nome-do-projeto
cd nome-do-projeto
git init
Via Windows (Interface):

Navegue até a pasta desejada no Explorador de Arquivos.

Clique com o botão direito e selecione "Abrir com Git Bash".

Execute: git init

O comando git init cria a pasta oculta .git, que armazena todo o histórico e configurações de versionamento.

1.2. Clonar um Repositório Remoto
Se o projeto já existe no servidor (GitHub/GitLab), utilize o clone para baixar a cópia completa:

Bash
git clone <URL-do-repositório>
2. Conexão Remota e Segurança (SSH)
2.1. Criar um Repositório Remoto
No GitHub, clique em "New".

Defina o Repository Name e a visibilidade (Public/Private).

Importante: Se você já iniciou o repositório localmente, não marque a opção "Initialize this repository with a README".

2.2. Configurar Chave SSH
O SSH permite autenticação segura sem digitar senha a cada comando.

Gerar Chave: No Git Bash, execute:

Bash
ssh-keygen -t ed25519 -C "seu-email@exemplo.com"
Localização: Pressione Enter para salvar no local padrão (~/.ssh/id_ed25519).

Adicionar ao GitHub:

Copie o conteúdo do arquivo público: cat ~/.ssh/id_ed25519.pub

No GitHub, vá em Settings > SSH and GPG keys > New SSH key.

Cole o conteúdo e salve.

2.3. Vincular Local ao Remoto
Com o repositório criado e o SSH configurado, conecte as duas pontas:

Bash
git remote add origin git@github.com:usuario/nome-do-repositorio.git
Verifique a conexão com: git remote -v

3. Ciclo de Alterações (Add, Commit e Pull)
3.1. Preparar Arquivos (Add)
Adiciona as mudanças ao "Staging Area" (índice).

Bash
git add .
. : Adiciona tudo o que foi alterado/criado no diretório atual.

git add arquivo.txt : Adiciona apenas um arquivo específico.

3.2. Registrar Mudanças (Commit)
Cria um snapshot do estado atual do projeto.

Bash
git commit -m "Explicação concisa da alteração"
3.3. Sincronizar (Pull)
Sempre baixe as atualizações do servidor antes de começar ou enviar algo:

Bash
git pull origin main
O pull combina os comandos fetch (baixar) e merge (unir ao seu código), garantindo que você não trabalhe sobre uma versão desatualizada.

4. O Passo "Push" (Enviar Alterações)
O Push é o comando que envia seus commits locais para o repositório remoto. É o momento em que seu trabalho se torna visível para a equipe.

Como realizar o Push:
Primeiro Push (Configuração de Branch):
Se for a primeira vez que você envia arquivos para um repositório novo:

Bash
git push -u origin main
(O parâmetro -u vincula sua branch local à remota permanentemente).

Push Rotineiro:
Para envios constantes após os primeiros passos:

Bash
git push origin main
Boas Práticas no Push:

Nunca dê Push sem Pull: Se alguém enviou algo antes de você, o Git bloqueará seu push. Faça o pull primeiro, resolva conflitos se houver, e então dê o push.

Revise antes de enviar: Use git status para ter certeza de que está enviando apenas o que pretendia.

Documentação atualizada em: 08/04/2026