#### Requisitos Funcionais ####
* O usuário cria uma conta
* O usuário procura um grupo de estudos
* O usuário forma grupo de estudos
* O usuário acessa o grupos de estudos
* O usuário posta conteúdo educativo
* O usuário pesquisa o conteúdo desejado
* O usuário seleciona quem deseja seguir
* O usuário responde publicações desejadas
#
#### Requisitos Não Funcionais ####
*Segurança*
* O sistema deve ser protegido contra acesso não autorizado.
* É proibida a postagem de conteúdos não educativos
* Necessita-se de credenciais seguras para acessar o sistema e suas informações.

*Usabilidade*
* O sistema deve ser acessível em diferentes aparelhos como celular, tablets, computadores etc.
* O sistema deve ser fácil de usar e entender.
* O tempo do carregamento deve durar no máximo 5 segundos.
* O sistema excluirá grupos vazios

*Desempenho*
* O tempo de carregamento de cada aba do sistema deve ser de no máximo 3 segundos.
* O sistema deve ser capaz de suportar um grande número de usuários.
* O sistema deve estar disponível 24hrs.
#
# Especificação de requisitos:

### 1. Os requisitos do sistema devem ser formalizados em uma especificação de requisitos;
### 2. O template das especificações suplementares pode ser utilizado para construir a especificação;
### 3. Crie uma seção para descrever os requisitos funcionais. Esses requisitos podem ser descritos utilizando casos de uso.
### 4. Crie seções para descrever os requisitos não funcionais;
### 5. Crie uma seção para descrever regras de negócio.

#

| ------------- | ------------- | ------------ | ------------ |


*Introdução*

Especificação suplementar do sistema, visando o entendimento e suas funcionalidades.

*Segurança*
* Os usuários devem confirmar o código que é mandado por e-mail todo mês.
* Só é permitido a criação de uma conta por e-mail, CPF e CNPJ.

*Usabilidade*

*Fatores Humanos*
* O texto deve ser facilmente visível dependendo de seu aparelho.
* A interface deve ser fácil de usar e com menus claros.

*O aplicativo é multiplataforma.*
* É possível acessá-lo em dispositivos Android, IOS e Tablets.

*Disponibilidade*
* Os servidores e base de dados do aplicativo devem mantê-lo disponível e atualizado frequentemente.
* O sistema deve funcionar 24 horas por dia e 7 dias na semana, quando existir o acesso à internet.

*Segurança do armazenamento de dados*
* As informações pessoais como CPF, nome e número ou endereço são restritos apenas ao próprio usuário.


*Desempenho*
* No sistema, a criação do grupo deve ser feita em até 5 segundos.

*Regra de Negócio*
| ID | Regra | Mutabilidade |
| -- | ----- | ------------ |
| 1  | Regras de negócios:<br/> Regras da criação de grupos, O grupo só pode ser criado por um usuário autenticado, deve possuir um assunto principal, e há um limite de 10 usuários por grupo.| Baixa. Está regra nunca deve ser alterada. |
| 2  | Regra de negócios:<br/> Regras de publicação, Todos os usuários podem publicar na página do grupo, porem só pode ser publicado conteúdos relacionados ao assunto principal.| Baixa. Está regra nunca deve ser alterada. |
| 3  | Regras de negócios:<br/> Regras de administração, O usuário que cria o grupo torna-se o administrados, assim podendo deletar conteúdos indevidos e usuários fantasmas ou que violem as regras, todo usuário que quiser entrar no grupo deve ser aceito pelo administrador. | Alta. Cada grupo usa regras diferentes. |