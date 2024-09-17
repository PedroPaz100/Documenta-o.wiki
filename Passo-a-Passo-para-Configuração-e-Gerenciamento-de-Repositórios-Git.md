#1. Criar um Repositório Local.

* Navegue até o diretório onde deseja criar o repositório. Se ainda não tiver um diretório, crie um novo.
Comandos:
mkdir nome-do-projeto(Cria o repositório)
cd nome-do-projeto
* Inicialize um novo repositório Git.
Se você já tem uma pasta com arquivos que deseja enviar para o Git, siga estes passos:

  * No Windows, abra o Explorador de Arquivos e navegue até a pasta desejada.
  * Clique com o botão direito na pasta e selecione "Abrir com Git Bash".
  * No Git Bash, execute o seguinte comando:git init
Esse comando cria um novo repositório Git vazio no diretório atual, criando uma pasta oculta chamada .git que contém todos os arquivos de configuração do repositório.
#2. Clonar um Repositório Remoto.

Quando você ainda não tem o repositório em sua máquina local, você deve usar o comando git clone. Esse comando copia todo o projeto e seu histórico de versões do repositório remoto para o seu ambiente local.
Comando: git clone <URL-do-repositório>
Após clonar, você terá uma cópia local do repositório, incluindo todos os arquivos e histórico de commits.
