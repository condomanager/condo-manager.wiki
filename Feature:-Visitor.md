# Feature: **Visitor**

This resource is responsible for manages all data regarding visitors to the condominium. 

## Who is a **Visitor**?
All persons who need access to the dependencies of the condominium but doesn't have employee or dweller status are considered as a visitor.

## Key Resource Requirements
* All Visitor must be linked to a residence;
* The residence's id informed by JSON should respect a previsous residence's id;
* All visitor must have at least a name; 
* It's possible to create a visitor with or without document;
* A visitor created by a dweller receives authorization to enter automatically

## Functionalitys
Main Endpoint:  **/visitors/** 

For each endpoint mapped usining 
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
