### Welcome to the Condo Manager wiki!

This Spring Boot project is built as a _REST API_ and has it's own framework. This framework has 3 layers: **_controllers_**, **_services_** and **_models_**.

* **_models_** are standard JPA Hibernate annotaded classes;
* **_services_** are the persistence layer; there are the _repositories_ (interfaces that extends both `CrudRepository` and `JpaSpecificationExecutor` from `SpringData`) and there are the _DAOs_ (classes that handles all the data access using the repositories directly);
* **_controllers_** are the gateway, mapping each endpoint of the the _API_; controllers are classes that handles all _http_ requests, proccesses them using the _DAOs_ directly, and deliveries a response;
