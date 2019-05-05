This resource is responsible for manages all data regarding visitors to the condominium. 

A visitor can be create by a Dweller or through a visit when the Concierge registers the entrance.

# Who is a **Visitor**?
All persons who need access to the dependencies of the condominium but doesn't have employee or dweller status are considered as a visitor.

# What is the **Visitor's** key requirements?
* All Visitor must be linked to a residence;
* The residence's id informed by JSON should respect a previsous residence's id;
* All visitor must have at least a name; 
* It's possible to create a visitor with or without document;
* A visitor created by a dweller receives authorization to enter automatically

# And what about the Parameters?
* Main Endpoint:  **/visitors/** 
* Profile Authority: **MANAGE_VISITORS**

# Let's talk about the funcionalities
This feature uses all funcionalities from de arch, and has some specific expedient to meet the needs of the application.
> _Important_ : Every resource that was not listed uses the default version of the architecture.

## **1. Create a new visitor**
```java
 @PostMapping(value = {"", "/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
or

```java
@PostMapping(value = {"/my-visitors"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
Create a new visitor using the validating rules from `_validateRequestDataForCreate_`. 
A visitor can be create by a Dweller or through a visit. In both cases it is mandatory to inform:
* The name of the visitor
* The residence that will receive the visit

If the author of creation is the Dweller, the `_authorizeDate_` will be set automatically and the visitor will be listed at the pré-authorized entry list.

## **2. Update a visitor**
```java
@PutMapping(value = {"/{id}", "/{id}/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
or 
```java
@PutMapping(value = {"/my-visitors/{id}"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
This resource allows to update a visitor with the exception of the `_authorizeDate_`. 
For safety, the residence_id and the createDate are overwritten with data retrieved from the database.

## **3. Delete a visitor**
```java
@DeleteMapping(value = {"/{id}", "/{id}/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
or
```java
@DeleteMapping(value = {"/my-visitors/{id}", "/my-visitors/{id}/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
No visitor are physically deleted from the system. The delete action performs an update of the information by adding the timestamp of the action in the field `_deleteDate_`

## **4. List the visitors of the user logged in **
```java
@GetMapping(value = {"/my-visitors"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
This resource retrieves all visits from the residence of the user logged in. 

## **5. Counts the visitors of the user logged in**
```java
 @GetMapping(value = {"/my-visitors/count"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
Responsible for counting all visits from the residence of the user logged in.
