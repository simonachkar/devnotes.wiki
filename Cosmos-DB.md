## Creating a Cosmos DB Account
A Cosmos DB account is a container for one or more databases. It connects to the Azure subscription for billing purposes.

When creating a Cosmos DB account, you choose the account’s name as well as the API. The API determines the way you want to interact with the database in the application, there are 5 APIs:
* Core (SQL) (document database, the database will be queryable)
* Gremlin (graph database)
* MongoDB (document database, if you're migrating from MongoDB)
* Azure Table
* Cassandra

## Request Unit
Good throughput is important to ensure that the database could handle a big volume of transactions. For example, if you're an e-commerce website you need the database to scale during sales or holidays.

> **Database Throughput**: 
> Number of reads and writes that a database can perform in a single second. You need to estimate correctly your database throughput to keep your customers happy.

To measure database throughput Cosmos DB uses a **Request Unit** (RU). RU usage is measured per second, so the unit of measure is **request units per second (RU/s)**. 

The number of RU/s must be reserved so that Cosmos DB can provide in advance.

A single request unit, 1 RU, is equal to the approximate cost of performing a single GET request on a 1-KB document using a document's ID. Use the Azure Cosmos DB [Capacity Planner](https://www.documentdb.com/capacityplanner) to estimate database costs.

So Cosmos DB usage is measured by RU/s, if you want to scale you need to increase or decrease the number of RUs used at a given time.

While estimating Request Unit, consider the following:
* Item size
* Item indexing (fewer RUs are consumed if you choose not to index some of your items in a container)
* Item property count 
* Indexed properties (an index policy on each container determines which properties are indexed by default)
* Data consistency 
* Query patterns (how complex is a query)
* Script usage 

If you exceed the throughput limits your request will be rate-limited. When a request is rate-limited, the request has to be retried again after a specified time interval.

* Minimum: 400 RU/s (1000 RU/s if you want to enable automatic scaling)
* Maximum: 250,000 RU/s

## Partition Key
A partition key is a value set once a collection is created and it cannot be changed without recreating the collection. A partition key helps create a partition strategy which will help scale-out instead of scaling-up.

A partition key organized the data into logical divisions, it can be `userID`, `productId`, etc... You'd want to distribute requests to avoid a **hot partition**, which is a single partition that has a lot more requests than the others.  

## Indexing
Three modes of indexing in CosmosDB
* Consistent: index is updated every time a new document is written to the collection. New queries use index right away.
* Lazy: index is updated at a lower priority. The read and write from the collection take a higher priority. Writes are cheaper because the index is not updated immediately.
* None: queries are expensive.

## Consistency Level
Consistency levels allow maximizing the availability and performance of the database.
 
Consistency Level | Guarantees 
------------------|-----------
Strong | Reads are guaranteed to return the most recent version of an item.
Bounded Staleness | Reads lag behind writes by at most k prefixes or t interval.
Session |  Monotonic reads, monotonic writes, read-your-writes, write-follows-reads.
Consistent Prefix | Updates returned are some prefix of all the updates, with no gaps.
Eventual | Out of order reads. Consumes the least amount of request units per operation.


# Cosmos DB Cheatsheet 📝
```shell
# Creating a Cosmos DB account
az cosmosdb create --resource-group $RESOURCE_GROUP --name $ACCOUNT_NAME

# Create database
az cosmosdb database create --resource-group $RESOURCE_GROUP --name $ACCOUNT_NAME --db-name $DB_NAME

# Create collection
az cosmosdb collection create --resource-group $RESOURCE_GROUP --name $ACCOUNT_NAME \ 
                              --db-name $DB_NAME \
                              --collection $COLLECTION_NAME \ 
                              --partition-key-path /id \
                              --throughput 400
```