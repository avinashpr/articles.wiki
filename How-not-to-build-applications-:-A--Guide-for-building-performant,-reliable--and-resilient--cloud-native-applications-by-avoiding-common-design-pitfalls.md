# Introduction
There are tons of materials out there which talks about how to build cloud native applications and what are the best practises to be followed. This article is an attempt to highlight the common design pitfalls which are not generally called out but makes a lot of difference in terms of scaling  and ease of maintenance of cloud native applications.

## Connection pooling 
All most all applications will  have a need to persist, update and retrieve data from some sort of persistence. The persistence store can be a transactional database , document store or NOSQL , graph DB etc. Irrespective of type , vendor or network configuration , there is a cost involved in obtaining connection to these persistence store . Obtaining connection implies data being transferred over the network, server authenticating the client and other over heads . Maintaining the pool of connections in the client side  minimizes the cost and reduces the impact on latency. Solutions like [Hikari](https://github.com/brettwooldridge/HikariCP) are  widely used in applications for implementing effective connection pooling.  But the pool configuration has  to be tuned according the application needs and any miss configuration might lead to production down times. The auto scaling feature of cloud native applications increases the complexity  and is very m

## Pagination

## Caching

## Indexes

## Migration scripts : do and don'ts

## Observability and metrics

## Throttling and rate limiting

## Synchronous and asynchronous actions 
