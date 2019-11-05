# Todos os CRUD's do sistema seguem um tipo de padrão, este padrão pode ser dividido em 2 modos.

## Requisição assíncrona (AJAX)
Este método consiste em identificar uma ação (como o clique de um botão) pela classe ou id dele e a partir disso executar uma ação assíncrona (sem trocar de página) e efetuar a ação, esta ação geralmente dispara um modal que se molda com base no botão clicado. Este conjunto de ações se dividem em 3 páginas.

Index: Página inicial em PHP onde geralmente exibe todos os itens que foram cadastrados, em cada um destes itens tem a opção de visualização, edição ou exclusão podendo ter mais ou menos opções com base na página. Esta página possui uma conexão com a pagina 'requisicao-ajax'.

requisicao-ajax: Página em JavaScript que com a ajuda do JQuery identifica se alguma ação ocorre na página Index, tal identificação é feita caso algum botão é clicado, por meio do id ou classe essa pagina identifica o botão em questão. Apos isso as requisições Ajax são envidadas para a página de verificação junto com uma ação a ser executada. Essa página também dispara os modais e retorna valores para a Index.

verificacao: Página em PHP que identifica a ação que a pagina de requisicao-ajax e com base nisso efetua uma query ao banco de dados e retorna ou não um valor a página de requisição-ajax com base na ação.

## Requisições Síncronas (PHP)
Diferente do método anterior, aqui não possui o javascript/Ajax/modal, as ações são feitas por meio de links que levam a uma página que se molda com base na ação (Cadastrar/Atualizar), e nesta página possui um formulário que identifica os dados informados e manda a pagina de verificação. Este método possui 3 páginas.