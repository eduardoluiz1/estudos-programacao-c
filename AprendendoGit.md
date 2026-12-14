# DOCUMENTAÇÃO DE APRENDIZADO SOBRE O GIT

Estou aproveitando o estudo da linguagem C e tambem aprendendo melhor a utilizar o git e o github.
Utilizando o GPT estou entendendo as etapas e os termos


Para clonar o repositorio para o pc:
entrar no vscode
instalar o git na maquina
usar o comando git clone
selecionar o endereço do repositorio no github
### IMPORTANTE: O CLONE SO É UTILIZADO PARA OBTER A COPIA QUANDO ELA AINDA NÃO EXISTE NAQUELE COMPUTADOR



- ## Padrão de chamada Conventional Commits:
- ## Prefixo	            Utilização
- #### feat:	    Nova funcionalidade ou código
- #### fix:	        Correção de erro
- #### docs:	    Documentação
- #### chore:	    Manutenção e organização
- #### refactor:	Reorganização de código

Exemplo de utilização no commit:
na mensagem usar: "chore: adiciona arquivo gitignore"
pois chore é utilizado para questoes de organização e manutenção então se eu procurar, no futuro, quais os parametros de organização e manutenção do repositorio eu so preciso buscar por "chore" e assim para cada um dos termos.

Estudei e criei o gitignore que serve para determinados arquivos sempre serem ignorados em momentos de carregamento para o repositorio de forma automotica conforme determinado nesse documento


para usar o pull voce deve ter algo que esta no repositorio e voce vai fazer upload para o novo pc. então com o projeto aberto dentro do vsCode voce usar o git pull no terminal e ele busca essa atualização no repositorio dentro do github e traz para a arvore dentro do vsCode

### LISTA DE COMANDOS UTEIS
- Comando Função
- #### git status           Verifica o estado dos arquivos
- #### git add	            Prepara alterações para commit
- #### git commit	        Registra uma versão
- #### git push	            Envia commits ao GitHub
- #### git pull	            Busca atualizações do GitHub
- #### git log --oneline	Exibe o histórico resumido
- #### git show --stat	    Detalha o último commit