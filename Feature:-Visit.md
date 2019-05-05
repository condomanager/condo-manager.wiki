The **Visit feature** allows the registration of all visits made to the condominium owners. 

In this way, this resource creates a list of visits authorized and denied, allowing total control of the entrances of people outside the condominium.

According to the condominium rule, a visit must be authorized by the resident, this action will be registered by the concierge.

# What is a **visit**?
A visit includes all kind of entrance at the condominium. So each time that a Uber/Taxi, delivery or any people who doesn't have employee or dweller status wants to entry at the condominium needs to be registered by the concierge.

# What is the Visit's key requirements?
* Every visit must have a valid residence;
* All visit must have a visitor's id
* A visit must have a license plate or a document

# And what about the Parameters?
* Main Endpoint: **/visits/**
* Profile Authority: **MANAGE_VISITS**

# About the Dates Rules
A visit could recevie five types of Dates, each one represents a status according the rules below:
* **createDate**: Every visit is created with this parameter;
* **authorizeDate**: Updated when the entry is authorized by the Dweller;
* **denyDate**: Updated if a visit don't receive the authorization from the Dweller;
* **closeDate**: Updated when the visit leaves;
* **deleteDate**: When a visit is entered in the wrong way the concierge can delete from the list, however the delete action performs an update of the information by adding a deletedate in the field.

The rules defined to alow each status' action is based on the table below:

|Action/Date    | AuthorizeDate | CloseDate | DenyDate | DeleteDate |
| :---          | :---          | :---      | :---     | :---       |
| **Authorize** | Null          | Null      | Null     | Null       |
| **Close**     | True          | Null      | Null     | Null       |
| **Deny**      | Null          | Null      | Null     | Null       |
| **Delete**    | Any           | Null      | Any      | Null       |
    
An **Anthorize** and a **Deny** action only happen if all other dates are `Null`. 

A **Close** action can't occur if there isn't a prefatore anthorizeDate, so a close only happen if there is a Authorize date and the DenyDate and the DeleteDate are `Null`.

The **Delete** action can ensue only if a visit wasn't closed or deleted before. Doesn't matter if has or hasn't an AuthorizeDate or a DenyDate.

# Let's talk about the funcionalities
This feature uses all funcionalities from de arch, and has some specific expedient to meet the needs of the application.
> _Important_ : Every resource that was not listed uses the default version of the architecture.

## **1. List all visits**
```java
@GetMapping(value = {"", "/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
``` 
Retrieve all visits using the parameters from `_defaultSearchParameters_`, visits with deleteDate are excluded from the list. 

```java
 protected Collection<SearchParameter> defaultSearchParameters() {
        List<SearchParameter> searchParameters = new ArrayList<>();
        searchParameters.add(new SearchParameter("deleteDate", SearchParameter.Operator.IS_NULL));
        return searchParameters;
    }
```
## **2. Create a visit**
```java
@PostMapping(value = {"", "/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
Create a new visit using the validating rules from `_validateRequestDataForCreate_`. 

Each visit must have a visitor's id informed, so the feature works with two possibilities:
1.  Pre-registered visitor: the concierge will choose from a list the visitor and save the visit;
2.  New visitor: the concierge informs the name of the visitor.

The first option retrieves the visitor's id and add to the `requestData` to save the visit. The second option uses the information of `name`, `document` (optional) and `residence_id` to create a new visitor liked to the residence.  

## **3. Update a visit**
```java
@PutMapping(value = {"/{id}", "/{id}/"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
It's not allowed to modify a visit, the way to fix a visit is using @Delete.

## **4. Delete a visit**
```java
@DeleteMapping(value = {"/{id}", "/{id}/"},produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
No visits are physically deleted from the system. The delete action performs an update of the information by adding the timestamp of the action in the field `_deleteDate_`

## **5. Authorize a visit**
```java
@PutMapping(value = {"/{id}/authorize"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
Adds the timestamp of the `_authorizeDate_`. This function works based on the Date Rules above.

## **6. Deny a visit**
```java
@PutMapping(value = {"/{id}/deny"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
Adds the timestamp of the `_denyDate_`. This function works based on the Date Rules above.

## **7. Close a visit**
```java
@PutMapping(value = {"/{id}/close"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
Adds the timestamp of the `_closeDate_`. This function works based on the Date Rules above.

## **8. List the visits of the user logged in**
```java
 @GetMapping(value = {"/my-visits"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
This resource retrieves all visits from the residence of the user logged in. 

## **9. Counts the visits of the user logged in**
```java
 @GetMapping(value = {"/my-visits/count"}, produces = MediaType.APPLICATION_JSON_UTF8_VALUE)
```
Responsible for counting all visits from the residence of the user logged in.