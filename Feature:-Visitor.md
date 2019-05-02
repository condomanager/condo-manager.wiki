# Recurso Visitor

Este é o recurso responsável pelo gerenciamento dos dados referentes aos visitantes do condomínio. São considerados visitantes todas as pessoas que necessitam acessar as dependências do condomínio e não possuem status de morador, proprietário ou funcionário.

Assim, temos a funcionalidade que gerencia todos os aspectos relacionados aos **visitantes**.

## Funcionalidades

O recurso possui como Endpoint **/visitors/** 

As funcionalidades são definidas de acordo com o tipo de autorização de perfil:

Perfis com autorização **MANAGE_VISITORS**:

_@overrides_
* @GETMapping(value = {"/"}) - Retorna a lista de todas as visitas ativas. 
* GET /count/ – Retorna o total de visitas ativas.
* POST / - Cadastrar uma nova visita.
* GET /{id}/exists – Verifica se uma visita existe.
* GET /{id} – Retorna as informações de uma determinada visita.

Funcionalidades especificas: Todas armazenam Date() da ação
* PUT /{id}/authorize/ – Autorizar de entrada de uma visita.
* PUT /{id}/deny/ – Negar entrada de uma visita. 
* PUT /{id}/cancel/ – Cancelar uma visita.
* PUT /{id}/close/ – Registrar a saída de uma visita.
