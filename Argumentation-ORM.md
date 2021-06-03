# Orm

We hebben gekozen voor een ORM zodat we code first een database kunnen opzetten. Dit zorgt ervoor dat het aanpassen en opzetten van de database geheel vanuit backend code gedaan worden in plaats van database scripts. Dit scheelt een hoop werk en is overzichtelijk. 

Om een ORM te kiezen hebben we gekeken naar ORMs die aansluiten op onze backend framework keuze .net core.

| Criteria		| Weight	| Entity framework core	| NHibernate	| Dapper	| LINQtoDB	|
|-----------------------|---------------|-----------------------|---------------|---------------|---------------|
| Schaalbaarheid	| 8		| 9			| 8		| 8		| 8		|
| Onderhoud		| 7		| 9			| 7		| 4		| 7		|
| Documentatie		| 8		| 10			| 10		| 10		| 6		|
| Team kennis		| 5		| 5			| 6		| 0		| 0		|
| Community		| 8		| 10			| 5		| 3		| 1		|
| Ease of use		| 9		| 8			| 7		| 4		| 7		|
| Security		| 10		| 8			| 8		| 8		| 8		|
| Product maturity	| 6		| 10			| 10		| 7		| 6 		|
| Totaal		| 61		| 53.2			| 39.6		| 36.9		| 34.8		|

> (C., 2019), (L., 2021), (Dapper 1.25.0, 2014), (Dapper, sd), (Newest "dapper" Questions, 2021), (Peres, Stackify, 2020)