# 1. Criar um Repositório Local.

* Navegue até o diretório onde deseja criar o repositório. Se ainda não tiver um diretório, crie um novo.
Comandos:
   * mkdir nome-do-projeto(Cria o repositório)
   * cd nome-do-projeto
* Inicialize um novo repositório Git.
Se você já tem uma pasta com arquivos que deseja enviar para o Git, siga estes passos:
  * No Windows, abra o Explorador de Arquivos e navegue até a pasta desejada.
  * Clique com o botão direito na pasta e selecione "Abrir com Git Bash".
  * No Git Bash, execute o seguinte comando:git init  

Esse comando cria um novo repositório Git vazio no diretório atual, criando uma pasta oculta chamada .git que contém todos os arquivos de configuração do repositório.

# 2. Clonar um Repositório Remoto.

Quando você ainda não tem o repositório em sua máquina local, você deve usar o comando git clone. Esse comando copia todo o projeto e seu histórico de versões do repositório remoto para o seu ambiente local.  
Comando: git clone <URL-do-repositório>.

Após clonar, você terá uma cópia local do repositório, incluindo todos os arquivos e histórico de commits.

# 3. Adicionar Arquivos ao Repositório.
Após inicializar um repositório Git, você precisa adicionar arquivos ao índice de rastreamento do Git antes de poder fazer um commit. O comando git add é usado para preparar os arquivos para o commit.  
Comando:git add .  
* Descrição:  
  * git add é o comando utilizado para adicionar mudanças ao índice, ou seja, ao “staging area” do Git. O índice é uma área de preparação onde você coloca as alterações que deseja incluir no próximo commit.
  * . (ponto) após o git add significa "todos os arquivos e diretórios no diretório atual e seus subdiretórios". Esse comando adiciona todos os arquivos e alterações no diretório onde você está executando o comando, incluindo novos arquivos, arquivos modificados e arquivos excluídos (se você tiver removido arquivos).
* Observações:
  * Se você deseja adicionar apenas arquivos específicos ou um diretório específico, pode substituir o . pelo caminho dos arquivos ou diretórios desejados. Por exemplo, git add arquivo.txt ou git add pasta/.
  * Se você quiser remover arquivos do índice (caso tenha adicionado algo por engano), pode usar git reset para desfazer a adição antes de fazer o commit.
# 4.Faça o primeiro commit.
Após adicionar os arquivos ao índice com git add, o próximo passo é registrar essas mudanças no repositório Git usando o comando git commit. O commit é uma operação fundamental no Git que cria um ponto de salvamento no histórico do projeto. Cada commit inclui um conjunto de alterações, uma mensagem descritiva e informações sobre o autor e a data.  
Comando:git commit -m "Mensagem descritiva sobre as mudanças".  
* Descrição:
  * git commit é o comando usado para criar um commit. Ele registra as alterações adicionadas ao índice (ou “staging area”) no repositório.
  * -m é uma opção que permite incluir uma mensagem diretamente no comando. A mensagem deve ser entre aspas e deve descrever brevemente as mudanças feitas. Essa mensagem é importante para manter um histórico claro e compreensível das alterações no projeto.  
* Observações:
  * Mensagens de Commit: É importante escrever mensagens de commit claras e informativas. Uma boa mensagem ajuda a entender o contexto das mudanças quando você ou outros membros da equipe revisam o histórico do projeto. É uma boa prática seguir um padrão, como começar com um resumo breve e, se necessário, adicionar mais detalhes após uma linha em branco.
