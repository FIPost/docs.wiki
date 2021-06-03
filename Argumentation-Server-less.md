# Server-less computing

Op basis van onderzoek naar artikelen over de voor- en nadelen van serverless computing in vergelijken met de wat traditionelere keuze voor puur werken met containers zijn deze resultaten gevonden. (Chan, 2018)

| Voordelen					| Nadelen						|
|-----------------------------------------------|-------------------------------------------------------|
| Lagere serverkosten				| Vendor lock-in					|
| Automatisch opschalen				| 5 minute time-out lange functies			|
| Minder overhead infrastructuur development	| Dependencies complexe applicaties moeilijk		|
| Gaat goed samen met microservices		| Langere responsetijd (verholpen met prewarming)	|

Serverless architectuur is dus het meest ideaal bij applicaties die niet de hele tijd hoeven te runnen, als een applicatie lang stil staat maar op bepaalde tijden in moet springen, scheelt het veel kosten en development tijd om met serverless architectuur te werken.

### Welke provider?

Met Azure hebben we een provider die aansluit op het software landschap van Fontys, het sluit ook aan op de .NET omgeving en bij de licenties die wij als studenten van school krijgen. (Microsoft Azure, n.d.)

Amazon heeft AWS Lambda. Dit is een tried-and-true serverless provider die ook gebruikt wordt door bedrijven die bezig zijn in hetzelfde domein, zoals door PostNL. (Amazon, 2020)