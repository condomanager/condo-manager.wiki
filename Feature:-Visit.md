The **Visit feature** allows the registration of all visits made to the condominium owners. 

In this way, this resource creates a list of visits authorized and denied, allowing total control of the entrances of people outside the condominium.
According to the condominium rule, a visit must be authorized by the resident, this action will be registered by the concierge.

## What is a **visit**?
A visit includes all kind of entrance at the condominium. So each time that a Uber/Taxi, delivery or any people who doesn't have employee or dweller status wants to entry at the condominium needs to be registered by the concierge.

## What is the Visit's key requirements?
* Every visit must have a valid residence;
* All visit must have a visitor's name 
* A visit must have a license plate or a document

## And what about the Parameters?
* Main Endpoint: **/visits/**
* Profile Authority: **MANAGE_VISITS**

## About the Dates Rules
A visit could recevie five types of Dates, each one represents a status according the rules below:
* **createDate**: Every visit is created with this parameter;
* **authorizeDate**: Updated when the entry is authorized by the Dweller;
* **denyDate**: Updated if a visit don't receive the authorization from the Dweller;
* **departureDate**: Updated when the visit leaves;
* **deleteDate**: when a visit is entered in the wrong way the concierge can delete from the list, however no visits are deleted from the system. The delete action performs an update of the information by adding a deletedate in the field.

The rules defined to alow each action of status is based on the table below:

|Action/Date    | AuthorizeDate | CloseDate | DenyDate | DeleteDate |
| :---          | :---          | :---      | :---     | :---       |
| **Authorize** | Null          | Null      | Null     | Null       |
| **Close**     | True          | Null      | Null     | Null       |
| **Deny**      | Null          | Null      | Null     | Null       |
| **Delete**    | Any           | Null      | Any      | Null       |
    
An Anthorize and a Deny action only happen if all other dates are `Null`. 

A Close action can't happen if there isn't a prefatore anthorizeDate, so a close only happen if there is a Authorize date and the DenyDate and the DeleteDate are `Null`.

The Delete action can happen only if a visit wasn't closed or deleted before. Doesn't matter if has or hasn't an AuthorizeDate or a DenyDate.

## Let's talk about the funcionalities
This feature uses all funcionalities from de arch, bur some was overrided to meet the needs of the application.

#### _@overrides_ from **VisitController**

```java
@GetMapping(value = {"", "/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
``` 
Retrieve all visits using the parameters from _defaultSearchParameters_, visits with deleteDate are excluded. 

```java
@GetMapping(value = {"/count", "/count/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
Returns the total of visitors using the parameters from _defaultSearchParameters_.

```java
@PostMapping(value = {"", "/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
Create a new visit using the validating rules from _validateRequestDataForCreate_. 

```java
@PutMapping(value = {"/{id}", "/{id}/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
It's not allowed to modify a visit, the way to fix a visit is using @Delete.

```java
@GetMapping(value = {"/{id}/exists", "/{id}/exists/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
Check if there is a visit according to {id}.

```java
@GetMapping(value = {"/{id}", "/{id}/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
Retrieve the information of a visit according to {id}

```java
@DeleteMapping(value = {"/{id}", "/{id}/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
No visits are deleted from the system. The delete action performs an update of the information by adding the delete action date in the field _deleteDate_

```java
@PutMapping(value = {"/{id}/authorize"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```

```java
@PutMapping(value = {"/{id}/deny"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```

```java
@PutMapping(value = {"/{id}/close"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```




```java
 protected Collection<SearchParameter> defaultSearchParameters() {
        List<SearchParameter> searchParameters = new ArrayList<>();
        searchParameters.add(new SearchParameter("deleteDate", SearchParameter.Operator.IS_NULL));
        return searchParameters;
    }
```