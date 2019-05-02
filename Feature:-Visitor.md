# Recurso Visitor

Este é o recurso responsável pelo gerenciamento dos dados referentes aos visitantes do condomínio. São considerados visitantes todas as pessoas que necessitam acessar as dependências do condomínio e não possuem status de morador, proprietário ou funcionário.

Assim, temos a funcionalidade que gerencia todos os aspectos relacionados aos **visitantes**.

## Funcionalidades

O recurso possui como Endpoint **/visitors/** 

As funcionalidades são definidas de acordo com o tipo de autorização de perfil:

Perfis com autorização **MANAGE_VISITORS**:

_@overrides_
* @GetMapping(value = {"/"}) - Retorna a lista de todos visitantes cadastrados. 
* @GetMapping(value = {"/count/"}) – Retorna o total de visitantes cadastrados.
* @PostMapping(value = {"/"}) - Cadastra um novo visitante.
* @PutMapping(value = {"/{id}", "/{id}/"}) - Altera informações de um visitante.
* @GetMapping(value = {"/{id}/exists"}) – Verifica se um visitante existe.
* @GetMapping(value = {"/{id}"}) – Retorna as informações de um determinado visitante.
* @DeleteMapping(value = {"/{id}", "/{id}/"}) - Atualiza o campo _deleteDate_ do visitante.

Funcionalidades especificas
* @GetMapping(value = {"/my-visitors"}) - 
