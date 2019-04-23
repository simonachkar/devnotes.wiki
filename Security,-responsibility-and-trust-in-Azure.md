Each system needs to be designed with security in mind. With Azure, security and responsibly are shared between you and them.

## Cloud security is a shared responsibility 
On the cloud, the responsibility is shared between the cloud provider (Azure) and the customer.
Security threats come in two categories:
* Physical Security: access buildings and servers physically. This is Microsoft’s problem. They are responsible for providing a safe place to put the servers.
* Digital Security: access over the network. It has a lot of moving parts, Microsoft takes care of some of the things here, like encrypting, TLS, firewalls, etc, and it gives the user monitor access and role-based access control (RBAC). But it’s up to the user to use the monitor access and configure auth roles.

Degree of responsibility varies according to the service type (SaaS, PaaS or IaaS) 

## Layered Approach Security
Azure uses defense in depth strategy. 

![Figure](https://docs.microsoft.com/en-us/learn/modules/intro-to-security-in-azure/media/defense_in_depth_layers_small.png)

Each layer provides protection so that if that one layer is breached, a sub-layer is already in place to prevent further exposure.

## Azure Security Center
Azure provide its users with a security center, a monitoring service that provides threat protection across all of the services in Azure (and on-premises). It provides the following benefits:
* Provides security recommendation
* Monitor security settings
* Detect malware and potential attacks
* Provide just-in-time access control for ports
It comes with 2 tiers:
* Free
* Standard ($15 per node per month)

## Identity and Access
* *Authentication* – the process of getting the identity of a person or service looking to access a resource.
* *Authorization* –   the process of getting what level of access an authenticated person or service has.

Azure provides services to manage both authentication and authorization through Azure Active Directory (Azure AD).

### Azure AD 
Azure AD is a cloud-based identity service. It has synchronization. This means that all your applications, whether on-premises, in the cloud, or even mobile can share the same credentials.

Services provided by Azure AD:

#### Authentication 
Verifying identity to access applications and resources, and providing functionality like self-service password reset, multi-factor authentication (MFA), a custom banned password list, and smart lockout services.

Multi-factor authentication (MFA): *Something you know* (security question),  *Something you possess* (mobile app that receives a notification or a token-generating device), *Something you are* (fingerprint or face scan used on many mobile devices)
	
#### Single-Sign-On (SSO)
SSO allows users to remember only one ID and one password to access multiple applications.

#### Application management.
You can manage your cloud and on-premises apps using Azure AD.

#### Business to business (B2B) identity services
Manage your guest users and external partners while maintaining control over your own corporate data Business-to-Customer (B2C) identity services. 

#### Device Management 
Manage how your cloud or on-premises devices access your corporate data.

## Encryption
Encryption is the process of making data unreadable and unusable to unauthorized viewers. 
To use or read the encrypted data, it must be decrypted, which requires the use of a secret key. 
* *Symmetric encryption* uses the same key to encrypt and decrypt the data. 
* *Asymmetric encryption* uses a public key and private key pair. Either key can encrypt but a single key can’t decrypt its own encrypted data. To decrypt, you need the paired key. Asymmetric encryption is used for things like Transport Layer Security (TLS) (used in HTTPS) and data signing.

Encryption is typically approached in two ways:
* *Encryption at rest* – encrypt data that has been stored on a physical medium (server disk, database, storage)
* *Encryption in transit* – data is encrypted when moving from one location to another.

Encryption on Azure:
* Raw Storage (Azure Storage Service Encryption, Encrypt  VM disks, Azure Disk Encryption).
* Encrypt databases using transparent data encryption (TDE).
* Encrypt secrets using the Azure Key Vault.

## Protect your network
Limiting and eliminating attacks from the internet. 

### Firewall
A firewall is a service that grants server access based on the originating IP address of each request. You create firewall rules that specify ranges of IP addresses. 
*  *Azure Firewall* – a managed, cloud-based, network security service that protects your Azure Virtual Network resources. It is a fully stateful firewall as a service with built-in high availability and unrestricted cloud scalability.  It is designed for non-HTTP/S protocols, like RDP, SSH and FTP. 
* *Azure Application Gateway* – a load balancer that includes a Web Application Firewall (WAF) that provides protection from common, known vulnerabilities in websites. It is specifically designed to protect HTTP/S traffic.
*  *Network virtual appliances (NVAs)* – ideal options for non-HTTP services or advanced configurations, and are similar to hardware firewall appliances.
	
### Azure DDoS Protection
Distributed Denial of Service (DDoS) attacks attempt to overwhelm a network resource by sending so many requests that the resource becomes slow or unresponsive.
Azure DDoS Protection provides 2 service tiers:
* Basic (free tier,  automatically enabled as part of the Azure platform)
* Standard (more advanced protection)

### Controlling the traffic inside your virtual network (VNet)
In VNets it is important to limit communication between resources to only what is required. 
* Network Security Groups (NSGs)  allow to filter network traffic to and from Azure resources in an Azure virtual network.
* Virtual private network (VPN) connections are used for establishing secure communication channels between networks. 

## Protect shared documents
*Microsoft Azure Information Protection* (MSIP or sometimes referred to as AIP) is a cloud-based solution that helps organizations classify and optionally protect documents and emails by applying labels.

![Figure](https://docs.microsoft.com/en-us/learn/modules/intro-to-security-in-azure/media/6-info-protect-recommend-callout.png)

## Azure Advanced Threat Protection (ATP)
Azure ATP identifies and detects threats, fake identities, and malicious insider actions. It provides a portal through which you can monitor and respond to suspicious activity. You need to purchase this service on its own. 
