[[Home](https://github.com/manoelnetom/CES-web/wiki)]
* Líder: Helis Freitas

## Sprint 1:
* Deadline: 26/09/207
* Tarefas:

    1.Cadastrar tipo objeto:
     - Descrição da tela de cadastro:
       - SENDO um administrador EU QUERO cadastrar um tipo de objeto PARA depois associá-lo a um objeto. De       forma que eu possa identificar a categoria a qual o objeto pertence.

      Cenário 1: Tipo de objeto não cadastrado no sistema
      DADO QUE o administrador está na tela de cadastro
      E insere o nome do tipo do objeto
      QUANDO apertar no botão “Salvar”
      ENTÃO O sistema deve exibir a mensagem informando “O Tipo de objeto <nome do objeto> foi adicionado com sucesso.
    
      Cenário 2: Tipo de objeto já existe no sistema
      DADO QUE o administrador está na tela de cadastro
      E insere o nome do tipo do objeto
      QUANDO apertar no botão “Salvar”
      ENTÃO O sistema deve exibir a mensagem informando “O Tipo de objeto <nome do objeto> já está cadastrado"

      Cenário 3: Administrador não informa o nome do tipo de objeto
      DADO QUE o administrador está na tela de cadastro
      E não insere o nome do tipo do objeto
      QUANDO apertar no botão “Salvar”
      ENTÃO O sistema deve exibir a mensagem informando "O preenchimento do campo é obrigatório"

   2.Cadastrar Objeto:
    - Descrição da tela de cadastro:
       - SENDO um administrador EU QUERO cadastrar um objeto de um determinado tipo PARA posteriormente ser reservado por um usuário ou grupo de usuários.
     
      Cenário 1: Objeto não cadastrado no sistema
      DADO QUE o administrador está na tela de cadastro de objeto
      E insere o nome e código do objeto
      E seleciona o tipo de objeto de uma lista 
      QUANDO apertar no botão “Salvar”
      ENTÃO O sistema deve exibir a mensagem informando “O objeto <nome do objeto> foi adicionado com sucesso.
      
      Cenário 2: Objeto não cadastrado no sistema de um tipo não pré-cadastrado
      DADO QUE o administrador está na tela de cadastro de objeto
      E verifica que o tipo de objeto desejado não está na lista
      QUANDO apertar no botão “+”
      ENTÃO O sistema deve exibir a tela de cadastro de tipo de objeto

      Cenário 3: Código do objeto já existe no sistema
      DADO QUE o administrador está na tela de cadastro de objeto
      E insere o código do objeto já existente no sistema
      QUANDO apertar no botão “Salvar”
      ENTÃO O sistema deve exibir a mensagem informando “O código informado já existe no sistema"

      Cenário 4: Administrador não informa o nome do tipo de objeto
      DADO QUE o administrador está na tela de cadastro
      E não insere o nome do tipo do objeto
      QUANDO apertar no botão “Salvar”
      ENTÃO O sistema deve exibir a mensagem informando "O preenchimento do campo é obrigatório"
     - Representa o objeto a ser reservado pelo usuario do sistema.Ex: chave do laboratório 05.
     - Possui os campos: id, tipo de objeto (FK), codigo, descricao.

   3.Layout Admin:
     - Interface restrita ao administrador

## Sprint 2:

* Deadline: 02/10/2017

* Tarefas:
   1. Cadastrar usuário

   2. Cadastrar grupo de usuário

## Sprint 3

* Deadline: 08/10/2017

  1. Adicionar permissão Objeto x grupo de usuário

## Sprint 4

Período: 14/10/2017

1.Layout Público

2.Reservar objeto

## Sprint 5

* Deadline: 20/10/2017

1.Confirmar Retirada

2.Confirmar Devolução

## Sprint 6

* Deadline: 26/10/207

1.Relatórios diversos