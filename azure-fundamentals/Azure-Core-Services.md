# Azure Compute
On-demand computing services for running cloud-based applications.
- VMs
- Containers
- Azure App Services
- Serverless

## VMs
- IaaS
- Total control over OS 
- Custom software
- Custom hosting config

> "Lift and Shift": moving from a physical server to the cloud

### Availability sets
Logical grouping of 2 or more VMs that help keep app available for **planned maintenance** (When Microsoft update some Azure underlying fabric, e.g security patches, adding features) and **unplanned maintenance** (Hardware failure)

**NO COST FOR AVAILABILITY SETS**

### VM Scale set
Scaling the VM instead of getting a new one (in case of update have to update all, when using scale set it's still one VM)

### Azure Batch 
Large-scale job scheduling and computer management with the ability to scale to a lot of VMs

## Containers
Run multiple instances of an application on a single VM.
Microsoft supports:
- Azure Container Instances (ACI) that uses Docker or other alike services 
- Azure Kubernetes Service 
> Microservices: scale independently, completely autonomess

## Azure App Services
- Web Apps
- API Apps
- Web Jobs
- Mobile Apps

## Serverless
- Azure functions (code)
- Azure logic apps (ui)

# Azure Storage
- Cloud-based
- Secure
- Scalable

## Azure SQL Database
- Strucuted
- DaaS
- Uses Microsoft SQL Server Database engine

## Cosmos DB
- Semi-strucuted
- Schema-less data storage

## Azure Blob Storage
- Unstructured 

## Data Lake Storage Gen2
- Data Analytics
- Structured & unstructured

## Azure Files
- Storing and accessing files

## Azure Queue
- Large numbers of messages that can be accessed from anywhere in the world
- Create a backlog of work and to pass messages between different Azure web services
- Distribute load among different web servers 
- Build resilience against failures

## Disk storage
- Disks for VMs

# Azure Networking
## Loosely coupled
- Components have little or no knowledge about one another
- Components must agree on a standard form of communication
- Can be updated separately 
- Ability to add and remove web services to solution without affecting it
- Scaled proportionally

## N-tier Architecture
- An architectural pattern that can be used to build loosely coupled systems
- Divide applications into 2 or more logical tiers
- Architecturally, a higher tier can access a lower tier but not vice-versa
- Example: 3-tier is Web (Interface) + App (Logic) + Data (Storage)

# Azure Networking:
- High Availability
- Resiliency
- Load Balancer (traffic) 
- Traffic Manager (different regions)