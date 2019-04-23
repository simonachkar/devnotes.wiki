
## Azure Policy 
Azure Policy is a service in Azure that is used to define, assign and manage standards for resources in an Azure environment. It,
* prevents the creation of disallowed resources
* ensures new resources have specific settings applied
* run evaluations 

## Creating a Policy
To apply a policy, we have to:
1. Create a policy definition
2. Assign a definition to a scope of resources
3. View policy evaluation results

### Policy Definition
A policy definition expresses what to evaluate and what action to take. 

For example, you could ensure all public websites are secured with HTTPS, prevent a particular storage type from being created, or force a specific version of SQL Server to be used. 

### Assign a definition to a scope of resources
Once one or more policy definitions are defined, you’ll need to assign them. 

A *policy assignment* is a policy definition that has been assigned to take place within a specific scope. 

![Figure](https://docs.microsoft.com/en-ca/learn/modules/intro-to-governance/media/2-policy-parameters.png)

### Policy effects
Requests to create or update a resource through Azure Resource Manager are evaluated by Azure Policy first.

Each policy definition in Azure Policy has a single effect. That effect determines what happens when the associated policy rule is matched. When that happens, Azure Policy will take a specific action based on the assigned effect.

**Policy Effect** -> **What happens?**
**Deny** -> The resource creation/update fails due to policy.

**Disabled** -> The policy rule is ignored (disabled). Often used for testing.

**Append** -> Adds additional parameters/fields to the requested resource during creation or update. A common example is adding tags on resources such as Cost Center or specifying allowed IPs for a storage resource.

**Audit**, **AuditIfNotExists** -> Creates a warning event in the activity log when evaluating a non-compliant resource, but it doesn’t stop the request.

**DeployIfNotExists** -> Executes a template deployment when a specific condition is met. For example, if SQL encryption is enabled on a database, then it can run a template after the DB is created to set it up a specific way.

You can view policy evaluation results in the dashboard.

## Initiatives
Initiatives are used to manage many Azure policies.  Initiative definitions simplify the process of managing and assigning policy definitions by grouping a set of policies into a single item.

> Even if you have a single policy, we recommend using initiatives if you anticipate increasing the number of policies over time

## Azure Management Groups
Azure allows an organization to configure access, permissions, resources, etc, for a specific division of a company (HR, Marketing, IT, …) . 

![Figure](https://docs.microsoft.com/en-ca/learn/modules/intro-to-governance/media/4-management-groups-tree.png)

## Azure Blueprint
Azure Blueprint  tools help with auditing, traceability, and compliance with deployments. It allows to define a *repeatable set of Azure resources* that implement unique standards, patterns, and requirements. 

Blueprint enables development teams to rapidly build and deploy new environments following the organizational compliance with a set of built-in components that speed up development and delivery.

### Azure Blueprints vs Azure Resource Manager Templates
When Azure Resource Manager Templates deploy resources, they have no active relationship with the deployed resources (they exist in a local environment or source control). 

With Azure Blueprint, each deployment is tied to an Azure Blueprint package. This means that the relationship with resources will be maintained, even after deployment. Managing relationships, in this way, improves auditing and tracking capabilities.

## Monitor service health
Azure provides two primary services to monitor the health of your apps and resources.
1. Azure Monitor
2. Azure Service Health

### Azure Monitor
Collects, analyzes and acts on telemetry from the Azure environment. It gathers information from different sources: 
* Application monitoring data (Data about the performance and functionality of the code you have written, regardless of its platform)
* Guest OS monitoring data (Data about the operating system on which your application is running. This could be running in Azure, another cloud, or on-premises)
* Azure resource monitoring data (Data about the operation of an Azure resource)
* Azure subscription monitoring data (Data about the operation and management of an Azure subscription, as well as data about the health and operation of Azure itself)
* Azure tenant monitoring data (Data about the operation of tenant-level Azure services, such as Azure Active Directory)

### Azure Service Health
Azure Service Health provides up-to-date status information about the health of Azure services.






















