# History of searching and fetching candidates

## JPA Criteria for fetching entities
## Elastic search for text searching

OLD SEARCH

***

NEW SEARCH

## Replace criteria search with SQL search retrieving ids, then fetching entities by ids.
This allowed the same SQL used to generate stats to be reused for searches.

## For text search replace Elasticsearch with Postgres text search

## Introduce DTOType to only load entity data needed
Avoided unnecessary joins. Also reduced amount of data transferred - although that has a minor impact on performace.

OLD FETCHING

***

NEW FETCHING

## Extract DTOs instead of entities
Entities are best for read write but are unnecessary and inefficient for DTOs

Load JSON object for each candidate, computed on Postgres server and retrieved in a single access. Then Jackson used on the server to convert the JSON to a DTO (Java POJO).

Two levels of caching:
1. Special table of candidate id to Candidate JSON
1. Redis cache of the same
