## Resource Groups
Resource groups are a logical grouping of resources deployed on Azure like  VMs, applications, database instances… Only members of resource groups can access these specific resource groups. 
* Resources can be moved between resource groups at any time. 
* Resource groups can’t be nested. 
* If a resource group was deleted, all resources contained within will also be deleted.
* Role-based access control (RBAC) permissions can be applied to resource groups.
	
## Tags
* Tags are used to organize resources.  For example, by department (like finance, marketing, and more) or environment (prod, test, dev), etc…
* A resource can have up to 15 tags. 
* Not all resources support tags, so you will want to confirm that your resource type supports them.
* Tags applied at a resource group level cannot be propagated to resources within the resource group. (Tags are not inherited. You need to apply tags to every supported resource that you need to be tagged.)
	
```shell
az resource tag --tags Department=Finance \
       --resource-group rg-name \
       --name msftlearn-vnet1 \
       --resource-type "Microsoft.Network/virtualNetworks"
```

## RBAC 
Role-based access control (RBAC):
* Allow one user to manage VMs in a subscription, and another user to manage virtual networks.
* Allow a database administrator (DBA) group to manage SQL databases in a subscription.
* Allow a user to manage all resources in a resource group, such as VMs, websites, and virtual subnets.
* Allow an application to access all resources in a resource group.

## Resource locks
Resource locks are a setting that can be applied to any resource to block modification or deletion. Resource locks can set to either Delete or Read-only. 
* Delete – allow all operations against the resource but block the ability to delete it.
* Read-only – only allow read activities to be performed against it, blocking any modification or deletion of the resource. 
Resource locks can be applied to subscriptions, resource groups, and to individual resources, and are inherited when applied at higher levels.

![Figure](https://docs.microsoft.com/en-ca/learn/modules/control-and-organize-with-azure-resource-manager/media/6-add-lock.png)


