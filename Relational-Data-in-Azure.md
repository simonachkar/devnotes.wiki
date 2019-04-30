# Azure SQL Database
One Azure SQL logical server to admin all the SQL databases, control logins, firewall, and security policies.

Azure SQL Database has two purchasing models: DTU and vCore.

### DTUs (Database Transaction Unit)
DTU is a simple, preconfigured purchase option. Fixed combinations of compute, storage, and IO resources.

eDTUs (elastic DTU) allows to choose one price but allow each database to consume fewer or greater based on its load. 

> **SQL Elastic pool** is a pool of resources shared between eDTUs

### vCore
vCore gives more control on resources. 

## Collation
Rules to compare data. 

Example: SQL_Latin1_General_CP1_CI_AS 
* **Latin1_General**: the family of Western European languages.
* **CP1**: a popular character encoding of the Latin alphabet.
* **CI**: comparisons are case insensitive. For example, "HELLO" == "hello".
* **AS**: comparisons are accent sensitive. For example, "résumé" != "resume".

## Security 
* User accounts to restrict database access (authentication and authorization)
* Virtual networks to restrict network access 
* Firewall rules to restrict server access
