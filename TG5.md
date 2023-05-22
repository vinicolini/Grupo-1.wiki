![image](https://github.com/vinicolini/Grupo-1/assets/111457079/70964207-0711-4565-b4fd-ea63e8851245)

* “BuscaGrupos” É usado para encontrar grupos, necessita do “InscreveGrupos”, para ver os grupos compatíveis de acordo com a pesquisa do usuário e tem acesso ao SGBD para acessar as informações do banco de dados e do, “VisualizaGrupos”, que é responsável em analisar os dados de inscrição.
* “Autenticador”, é necessário para a autenticação dos usuários inscritos nos grupos, é necessário o acesso ao SGBD.
* “AnalisaGrupos”, é responsável por analisar os processos necessários dos grupos, necessita do acesso ao SGBD.
* “AnalisaComentarios”, é usado para gerenciar o ambiente que há troca de mensagens com os usuários inscritos nos grupos, para isso é necessário o acesso ao SGBD.
* “AnalisaConteudos“, é responsável pelos conteúdos publicados nos grupos, ele necessita do componente “AnalisaUsuarios”, que gerencia as contas inscritas nos grupos, para realizar essa função é necessário acesso ao SGBD.
  


