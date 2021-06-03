![Pakket Service Model]()

Package service contains out of 2 domain objects: *Package* and *Ticket*.
1. Package is an object with data of a real package.
2. Ticket is a snapshot of the status of a package.

## Interfaces

**Package Interface**
| Naam			| Methode	| Endpoint	|
|-----------------------|---------------|---------------|
| GetPackageById	| GET		| /{id}		|
| GetAllPackages	| GET		| /		|
| AddPackage		| POST		| /		|
| UpdatePackage		| PUT		| /{id}		|
| DeletePackage		| DELETE	| /{id}		|


**Ticket Interface**
| Naam			| Methode	| Endpoint	|
|-----------------------|---------------|---------------|
| AddTicketToPackage	| POST		| /{packageId}	|
