# OPC TBB Architecture

TBB wants to keep candidates currently on the TBB Talent Catalog database separate from candidates who have been referred to register for OPC's extended candidate services. The simplest way to achieve this would be to simply flag candidates according to their preferences. Any candidate can opt in to either TBB's labour mobility services or OPC's extended services - or both. That information can be stored in a single database and candidates are only presented with the services that they have opted in for.

However, TBB wants two separate databases: one for TBB services (the existing Talent Catalog) and another for OPC services.

This is important to TBB so OPC have agreed to support it. The following diagrams are a simplified overview of this architecture.

## Original
```mermaid
flowchart TB
  subgraph AWS["AWS Cloud (Account: TBB)"]
    TC["Talent Catalog Server<br/>(Spring Boot)"]
    DB["TC database<br/>(Postgres)"]
    ADB["Anon database<br/>(Aurora)"]
    SE["Skills Extraction<br/>Service"]
    EA["External API<br/>Service"]

    TC -->|JDBC / SSL| DB
    TC -->|REST / HTTP| SE
    TC -->|REST / HTTP| EA
    EA -->|JDBC / SSL| ADB
  end
```

## Dual TC Server
```mermaid
flowchart TB
  subgraph AWS["AWS Cloud (Account: OPC)"]

    TBB_EA["TBB External API<br/>(driven by TBB Database)"]
    SE["Skills Extraction<br/>Service"]
    TBB_TC["TBB Talent Catalog Server<br/>(Spring Boot)"]
    TBB_ADB["TBB Anon database<br/>(Aurora)"]

    GRN_TC["GRN Talent Catalog Server<br/>(Spring Boot)"]
%% GRN_EA["GRN External API<br/>Service"]
%% GRN_ADB["GRN Anon database<br/>(Aurora)"]
    GRN_DB["GRN TC database<br/>(Postgres)"]

    TBB_TC -->|REST / HTTP| TBB_EA
    TBB_EA -->|JDBC / SSL| TBB_ADB
    TBB_TC -->|REST / HTTP| SE

    GRN_TC -->|REST / HTTP| SE
%%GRN_TC -->|REST / HTTP| GRN_EA
%%GRN_EA -->|JDBC / SSL| GRN_ADB
    GRN_TC -->|JDBC / SSL| GRN_DB
  end

  %% AWS Account: TBB
  subgraph TBB["AWS Cloud – Account: TBB"]
    TBB_DB["TBB TC database<br/>(Postgres)"]
  end

  %% Cross-account connections
  TBB_TC -->|JDBC / SSL Cross-account| TBB_DB

```

## Single TC Server
```mermaid
flowchart TB
  %% AWS Account: OPC
  subgraph OPC["AWS Cloud – Account: OPC"]
    TC["Talent Catalog Server<br/>(Spring Boot)"]
    ADB["TBB Anon database<br/>(Aurora)"]
    EA_TBB["TBB External API<br/>(driven by TBB Database)"]
    SE["Skills Extraction<br/>Service"]

    DB2["GRN TC database<br/>(Postgres)"]

    TC -->|REST / HTTP| SE
    TC -->|JDBC / SSL| DB2

    TC -->|REST / HTTP| EA_TBB
    EA_TBB -->|JDBC / SSL| ADB
  end

  %% AWS Account: TBB
  subgraph TBB["AWS Cloud – Account: TBB"]
    DB1["TBB TC database<br/>(Postgres)"]
  end

  %% Cross-account connections
  TC -->|JDBC / SSL Cross-account| DB1
```

## Dual TC Server - Servers and Database in same account

OPC has relocated its AWS account to London while the TBB account is based in the USA. Given that, connecting services across accounts adds unacceptable delays.


### Production

```mermaid
flowchart TB
  subgraph AWS["AWS Cloud - Account: opc-prod AccountID: 289896345557 Region: London eu-west-2"]
    GRN_SE["Skills Extraction<br/>Service"]

    GRN_TC["GRN Talent Catalog Server<br/>(Spring Boot: grn-prod)"]
%% GRN_EA["GRN External API<br/>Service"]
%% GRN_ADB["GRN Anon database<br/>(Aurora)"]
    GRN_DB["GRN TC database<br/>(Postgres: grn-prod)"]

    GRN_TC -->|REST / HTTP| GRN_SE
%%GRN_TC -->|REST / HTTP| GRN_EA
%%GRN_EA -->|JDBC / SSL| GRN_ADB
    GRN_TC -->|JDBC / SSL| GRN_DB
  end

  %% AWS Account: TBB
  subgraph TBB["AWS Cloud – Account: TBB (AccountID: 9684-5761-3372 Region: N. Virginia us-east-1)"]
    TBB_SE["Skills Extraction<br/>Service"]
    TBB_EA["TBB External API<br/>(driven by TBB Database)"]
    TBB_TC["TBB Talent Catalog Server<br/>(Spring Boot)"]
    TBB_ADB["TBB Anon database<br/>(Aurora)"]
    TBB_DB["TBB TC database<br/>(Postgres)"]


    TBB_TC -->|REST / HTTP| TBB_EA
    TBB_EA -->|JDBC / SSL| TBB_ADB
    TBB_TC -->|REST / HTTP| TBB_SE
    TBB_TC -->|JDBC / SSL| TBB_DB

  end

  %% Cross-account connections
  %%TBB_TC -->|JDBC / SSL Cross-account| TBB_DB

```

### Staging

```mermaid
flowchart TB
  subgraph AWS["AWS Cloud - Account: opc-staging AccountID: 164804461258 Region: London eu-west-2"]
    GRN_SE["Skills Extraction<br/>Service"]

    GRN_TC["GRN Talent Catalog Server<br/>(Spring Boot grn-staging)"]
%% GRN_EA["GRN External API<br/>Service"]
%% GRN_ADB["GRN Anon database<br/>(Aurora)"]
    GRN_DB["GRN TC database<br/>(Postgres grn-staging)"]

    GRN_TC -->|REST / HTTP| GRN_SE
%%GRN_TC -->|REST / HTTP| GRN_EA
%%GRN_EA -->|JDBC / SSL| GRN_ADB
    GRN_TC -->|JDBC / SSL| GRN_DB

    TBB_SE["Skills Extraction<br/>Service tc-skills-extraction"]
    TBB_EA["TBB External API tc-api<br/>(driven by TBB Database)"]
    TBB_TC["TBB Talent Catalog Server tc-server-opc-staging<br/>(Spring Boot)"]
    TBB_ADB["TBB Anon database<br/>(Aurora tc-api)"]
    TBB_DB["TBB TC database<br/>(Postgres tc-server-opc-staging)"]


    TBB_TC -->|REST / HTTP| TBB_EA
    TBB_EA -->|JDBC / SSL| TBB_ADB
    TBB_TC -->|REST / HTTP| TBB_SE
    TBB_TC -->|JDBC / SSL| TBB_DB
  end

```
***
***

# Searching and fetching candidates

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
