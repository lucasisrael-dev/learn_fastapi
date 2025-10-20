entidades:
  vendas
  pessoas
  lojas
  

rotas
  /upload
  /vendas
  /pessoas
  /lojas

/upload
  post: ler o arquivo enviado
        tratar os dados
        buscar os últimos 2 dias no banco
        carregar novas notas
        excluir notas canceladas

/vendas
  get: enviar todas as vendas da pessoa ou loja

/pessoas
  get: enviar dados resumidos de todas as pessoas cadastradas
  post: cadastrar uma pessoa
  patch: atualizar dados de uma pessoa
  delete: desativar o cadastro de uma pessoa
/pessoas/{cod_ope}
  get: enviar dados completos de uma pessoa

/lojas
  get
  post
  patch
  delete
/lojas/{cod_loja}
  get