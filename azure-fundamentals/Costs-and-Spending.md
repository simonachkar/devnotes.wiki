When predicting Azure costs, one should ask themselves the following questions:
* What will be this solution’s cost this fiscal year?
* Is there an alternate configuration I can use to save money?
* Can I estimate how a change would impact my cost and performance without putting it into a production system?

## Purchasing Options
### Three main customer types:
*Enterprise*
* Sign enterprise agreement with Azure
* Need to spend a negotiated amount on Azure services (paid annually)
* Have access to customized Azure pricing

*Web Direct*
* Pay general public prices 
* Monthly billing access through Azure Website

*Cloud Solution Provider (CSP)*
* Microsoft partner companies
* Build solutions on top of Azure for their customers

### Categories
Products and Services are arranged by category (VMs, Storage, SQL DB, Cosmos DB, Functions, etc…). When selecting the Azure products and services, the account is billed according to Azure’s pay-for-what-you-use model.

### Usage Meters
When provisioning Azure resources, Azure creates meter instances for that resource (e.g. compute hours, data transfer in/out, standard managed disks, IP address hours, etc…)

> De-allocating a VM is not the same as deleting a VM. De-allocation is like turning off a physical computer, the VM is not assigned to a CPU or network in the data center, but the disks and storage remains.

## Factors affecting costs
* Resource Types
* Services (from the Azure Marketplace)
	* Location (Some locations are cheaper than others)
* Azure billing zones 
	* Bandwidth is data moving in and out of the Azure datacenter and that costs money
	* Inbound data transfers (data coming into the Azure datacenter) are free most of the time
	* Outbound data transfers costs depend on the Billing Zone 

## Tools to help manage costs
### Azure Advisor
* Built-in Azure tool
* Provides recommendation on high availability, security, performance and *cost* 
	
### Azure Cost Management 
* Built-in Azure tool
* See all about where your cloud costs are going
* Can set budgets, schedule reports, etc…
	
### Cloudyn
* Microsoft subsidiary
* Track cloud usage for Azure, AWS and Google Cloud… 

### Total Cost of Ownership (TOC) Calculator 
* Useful tool to help predict cost savings
* [link](https://azure.microsoft.com/en-ca/pricing/tco/)

## Ways to save on infrastructure costs
### Use Azure Credit
* Visual Studio subscribers can get monthly credit benefits
* $50 (VS Professional) and $150 (VS Enterprise) per month
* Will create a separate subscription
* Does not carry financially-backed SLA (good for testing and development only)

### Use spending limits
* To ensure that one isn’t charged once credits are done
* Notify by email when the limit is exceeded

### Use reserved instances
* For VM workloads that are static and predictable and that is always running
* One-year or three-year term
* Payment required for the full-term upfront

### Choose low-cost locations and regions
Some locations are cheaper than others

### Research available cost-saving offers
Keep up-to-date with [Azure Update page](https://azure.microsoft.com/en-ca/updates/)

### Right-size underutilized virtual machines
* Resize machines to save on costs (e.g. from a Standard_D4sv3 to a Standard_D2sv3)
* Normally, Azure Advisor recommend right-sizing or shutting down VMs to save on costs
* Resizing a VM requires it to be stopped, resized, and then restarted.

### Deallocate VMs in off hours / Delete unwanted VMs
If some VMs only runs for a couple of hours deallocate them when done

### Migrate to PaaS or SaaS services
 PaaS is generally less expensive than IaaS because IaaS requires Azure to dedicate resources whereas PaaS gives Azure more flexibility because it takes control of the fractures.