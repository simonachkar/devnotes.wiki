> Microsoft provides more global presence than any other cloud provider with over 54 regions distributed worldwide. This infrastructure gives you the scale needed to bring your applications closer to users around the world. Azure also has dedicated regions to support government use and applications that need to be deployed in China so you can ensure data security and residency and meet compliance and resilience requirements for your customers no matter what type of business requirements you have.

## Datacenters 
* Azure is made up of datacenters all around the globe
* Azure organizes datacenters into **regions**

## Regions
* A geographical area on the planet that contains one or many datacenters that can network together with a low-latency network.
* When deploying a resource in Azure, a region must be chosen (France Central, US East, Canada West, China North, etc)

## Geographies
Azure divides the world into geographies to ensure that data residency, sovereignty, compliance, and resiliency requirements are honored within geographical boundaries. These geographies are: 
* Americas
* Europe
* Asia Pacific
* Middle East and Africa

## Availability Zones
Each availability zone is made up of several independent datacenters that come equipped with separate power, cooling, and networking. This way if one zone goes down the others continue to work.
Not all regions support Availability Zones, these regions have at least three availability zone:
* Central US
* East US 2
* West US 2
* West Europe
* France Central
* North Europe
* Southeast Asia

![4-availability-zones.png](https://docs.microsoft.com/en-ca/learn/modules/explore-azure-infrastructure/media/4-availability-zones.png)

## Region Pairs
Each region is paired with another region at least 300 miles away. This approach has a lot of advantages, including: 
* Replication of resources across geography which reduces the likelihood of interruptions 
* If there is an extensive Azure outage both regions can pair to solve the problem faster
* If a planned Azure update occurs*  a region can act as a backup while the other region updates

![5-region-pairs.png](https://docs.microsoft.com/en-ca/learn/modules/explore-azure-infrastructure/media/5-region-pairs.png)

## SLAs
Service Level Agreements (SLAs) are agreement that captures the specific terms that define the performance standards that apply to Azure.
### Performance Target
Like a grading system for Azure services. Each service is graded based on different things (like uptime guarantees or connectivity rates)
### Uptime and Connectivity Guarantees
These are some of the potential cumulative downtimes for various SLA levels over different durations:

 SLA %	| Downtime per week | Downtime per month | Downtime per year 
 --- | --- | --- | --- 
 99 | 1.68 hours | 7.2 hours | 3.65 days
99.9 |	10.1 minutes |	43.2 minutes |	8.76 hours
 99.99	| 1.01 minutes	| 4.32 minutes | 52.56 minutes
99.999 | 6 seconds |	25.9 seconds |	5.26 minutes

### Service Credits
If Azure underperform the user receives some credits. 

MONTHLY UPTIME PERCENTAGE | SERVICE CREDIT PERCENTAGE
--- | ---
< 99.9 | 10
< 99 |	25
< 95 | 100