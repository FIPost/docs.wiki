![Location Service Model]()

Location service consists out of 3 domain models: *Building*, *City*, and *Room*.
1. A City is a place where a Building is settled.
2. A Building is a real building or campus of fontys. a Building has an address object with delivery details
3. A Room is a collection point the package needs to be delivered to.

## Interfaces

| Naam			| Methode	| Endpoint	|
|-----------------------|---------------|---------------|
| CreateCity		| POST		| /		|
| GetAllCities		| GET		| /		|
| GetCityById		| GET		| /{id}		|
| DeleteCityById	| DELETE	| /{id}		|

- *CreateCity*: Creates a new City using data in a CityRequest.
- *GetAllCities*: Geeft een collectie van steden terug.
- *GetCityById*: Geeft een stad object terug dat bij het Id hoort.
- *GetCityByName*: Geeft een stad object terug dat bij de naam hoort
- *DeleteCityById*: Verwijder de stad die bij het Id hoort.
