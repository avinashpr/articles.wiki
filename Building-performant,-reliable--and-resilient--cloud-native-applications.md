# Introduction
 This article is an attempt to capture and highlight the best practises to be followed while building high performant cloud native applications by avoiding common design pitfalls  and following time tested  best practises .

All though most of these content comes from my personal experience building applications using java and springboot, these principles can be generalized and applied to any applications irrespective of tech stack.


## Connection pooling 
All most all applications will  have a need to persist, update and retrieve data from some sort of persistence. The persistence store can be a transactional database , document store or NOSQL , graph DB , etc. Irrespective of type , vendor or network configuration , there is a cost involved in obtaining connection to these persistence store . Obtaining connection implies data being transferred over the network, server authenticating the client and other overheads . Maintaining the pool of connections in the client side  minimizes the cost and reduces the impact on latency. Solutions like [Hikari](https://github.com/brettwooldridge/HikariCP) are  widely used in applications for implementing effective connection pooling.  But the pool configuration has  to be tuned according the application needs and any miss configuration might lead to production downtimes. The auto scaling feature of cloud native applications increases the complexity. For example , if the underlying persistence supports X connections and minimum connections in pool configuration is set to Y in application, then the connections will be exhausted after starting X/Y instance of application.  These scenarios has to the thought through during initial phase of development and pool configuration has to be tuned as per anticipated load on the system.

## Pagination
All most applications will have the requirement to fetch data from persistence store and display data in client applications. The data can be some kind of news feed, business report , data table etc. Irrespective of the nature/type of client , the data that is fetched and data that is transferred should have some upper limit enforced. Technology like GraphQL allows client to fetch the values for specific fields from pre defined schema.This will minimize the data transferred over the network . But it's up to applications to fetch only the required the data from persistence store.There are instances where developers make assumptions about the size of records in persistence and execute queries for fetching data without enforcing limits. These directly affects the performance (read garbage collection kicking off frequently) and also leads to crash with OOM errors. 
In short, it's very important to minimize and enforce the limit of data being transferred  and also enforce limit in data being fetched from persistence in a single query.

## Caching

Caching is often seen as "magic wand " for solving all performance issues . This is a gross misconception . Note that adding a centralized caching reduces the testability and maintainability score of the applications . Caching should be added only if there is a clear performance benefit. Most of the the modern database system have built in cache and serve frequently queried data without any I/O. With or without caching the network hop to fetch the data cannot be avoided. 

Then why do we use cache ? Caching ensures scalability and guarantees performance consistency by reducing the load on database/persistence layer .  If the database/persistence can support  X QPS without any CPU or memory spikes and when the QPS exceeds X, caching will help offload most of these queries thus ensuring scalability. Same thing applies to caching of static contents using CDN, scalability is ensured by decreasing the load  on web servers. 

## Indexes
As the applications evolves, newer use cases creep-up . Developers will be tempted to add more indexes to improve performance of queries without paying attention to existing indexes. The point to note here is indexes come with cost. Indexes are often stored in disk and copy of this in maintained in-memory for faster access . Any add, update and delete operation requires updation to index and this will impact the performance of these queries. Most of the databases use B-Tree for maintaining the index and changes to data implies rebalancing the B-tree.
The performance degrades further when there are parallel updates to table. Partitioning the table solves this problem to some extent ( with table even the index is partitioned)  but doesn't completely sole the problem. 
In short, before adding any new index, its very important to analyze the existing index and consider remodeling the persistence layer to serve newer use cases.
[Here](https://youtu.be/HubezKbFL7E) is an good content on dos and don'ts of database indexing.

## Migration scripts : do's and don'ts 
All applications using persistence will have to deal with schema evolution . There are third party solutions like [flywaydb](https://flywaydb.org/) which abstract the complexity of schema evolution across multi instance/ multi schema . Irrespective of the tool used, the schema modifications is done as part of new instance deployment . Any delays in execution of scripts will directly affect the uptime/availability of applications. Tools like flywaydb should be used only for DDL, not for DML. Some time developers might be tempted to use migration scripts for moving around the data or modifying the data. Depending on the amount of records in table , these commands might take seconds to minutes . This should be avoided at any cost . Even adding of new index also might take few minutes for table with million of records. Migration scripts should be strictly used only for DDL, not for DML. DML should be handled either pre or post deployment in application.

## Observability 

One of the drawbacks of microservice architecture is presence of too many failure points. Even though the  speed of development increases by enable multiple small teams to work in parallel and test in isolation before integration, the maintainability, testability and monitoring aspects gets compromised. 
Monitoring system enables alerting to avoid or rectifying known potential failure points. it doesn't help in dealing the unknowns . This is where Observability gains importance. Observability is nothing but the measure of diagnostic capability of entire system consisting of hardware and software . Observability is built using the logs , metrics and traces collected from the distributed system. The contents from logs , metrics and traces should be readable, easy to query and correlate. A common guidelines 

## Throttling and rate limiting

[Here](https://docs.microsoft.com/en-us/azure/architecture/patterns/rate-limiting-pattern) is a good article on rate limiting.
## Synchronous and asynchronous actions 
When designing API and workflow , it is very important to identify operations that have to be synchronous and  operations that have to be asynchronous . All API meant for synchronous operations should be deterministic in nature . Any operation taking longer time to complete will directly impact the end user experience. Operations like bulk load of data via file , uploading of binary data etc , downloading of data are not deterministic (with respect to latency ) and hence it is advisable to make these operations to asynchronous.

# Conclusion
End of the day, software architecture is all about trade-off . Some time speed takes precedence over perfection . In this case it's important to keep the components as modular as possible to facilitate refactoring at later point of time. Remember never to sacrifice the [12 factor principle ](https://12factor.net/) for building applications. Happy building !!