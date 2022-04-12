#### Introduction

Azure Container Apps is build based on Azure Kubernetes Service as the backend platform. 

Hence, the guidance on configuring an Azure Container Apps environment on a VNET locked down with Network Security Group rules closely matches what exists there for Azure Kubernetes Service.

Some of the outbound dependencies required for an AKS cluster to be functional are purely FQDN names, hence locking down an AKS cluster with pure NSGs are not possible. See documentation on [Limit Egress Traffic on AKS](https://docs.microsoft.com/en-us/azure/aks/limit-egress-traffic).

It is still possible to lock down via NSGs to more restrictive rules than the default rules on a Network Security Group. The recommended practice is to lock down the cluster with a combination of NSGs and Firewall to fully secure the cluster.


#### The inbound allow rules needed on the NSG are
-----------------------------------------------
Protocol | Port | ServiceTag | Description |
---------| -----| --------------|-------------|
Any | * | Control Plan Subnet Address Space | Allow communication between IPs in the control plane subnet. (This would have been passed to creation of the container app environment. e.g. 10.0.0.0/21)
Any | * | App Subnet Address Space | Allow communication between nodes in the App subnet. (This would have been passed to creation of the container app environment. 10.0.8.0/21)

#### The outbound allow rules with ServiceTags needed on NSG are

-----------------------------------------------
Protocol | Port | ServiceTag | Description |
---------| -----| --------------|-------------|
UDP | 1194 | AzureCloud.[region] | Required for Internal AKS secure connection between underlying nodes and control plane. Replace [region] with the region where Container Apps was deployed.
TCP | 9000 | AzureCloud.[region] | Required for Internal AKS secure connection between underlying nodes and control plane. Replace [region] with the region where Container Apps was deployed.
TCP | 443 | AzureMonitor | Allows outbound calls to Azure Monitor

#### The outbound allow rules with wild card IP rules are below. Since these rules require allowing all IPs, it is recommended customers use a Firewall solution to lock down to specific FQDNs

-----------------------------------------------
Protocol | Port | IP | Description |
---------| -----| --------------|-------------|
TCP | 443 | * | Allow All outbound on port 443 provides a way to allow all FQDN based outbound dependencies which do not have a static IP
UDP | 123 | * | NTP server. If using firewall, allow list ntp.ubuntu.com:123
Any | * | Control Plan Subnet Address Space | Allow communication between IPs in the control plane subnet. (This would have been passed to creation of the container app environment. e.g. 10.0.0.0/21)
Any | * | App Subnet Address Space | Allow communication between nodes in the App subnet. (This would have been passed to creation of the container app environment. 10.0.8.0/21)

#### Outbound FQDN dependencies for firewall configuration
----------------------------------------------
FQDN | Protocol | Port | Description
-----|------|----------|-----------------------
*.hcp.[region].azmk8s.io | HTTPS | 443 | Required for Internal AKS secure connection between nodes and control plane
mcr.microsoft.com | HTTPS | 443 |	Required to access images in Microsoft Container Registry (MCR). This registry contains first-party images/charts (for example, coreDNS, etc.). These images are required for the correct creation and functioning of the cluster, including scale and upgrade operations.
*.data.mcr.microsoft.com | HTTPS | 443 | Required for MCR storage backed by the Azure content delivery network (CDN).
management.azure.com | 	HTTPS | 443 | Required for Kubernetes operations against the Azure API.
login.microsoftonline.com | HTTPS | 443 |	Required for Azure Active Directory authentication.
packages.microsoft.com	| HTTPS | 443 | This address is the Microsoft packages repository used for cached apt-get operations. Example packages include Moby, PowerShell, and Azure CLI.
acs-mirror.azureedge.net | HTTPS | 443 | This address is for the repository required to download and install required binaries like kubenet and Azure CNI.
dc.services.visualstudio.com | HTTPS | 443 | This endpoint is used for metrics and monitoring telemetry using Azure Monitor.
*.ods.opinsights.azure.com | HTTPS | 443 | This endpoint is used by Azure Monitor for ingesting log analytics data.
*.oms.opinsights.azure.com | HTTPS | 443 | This endpoint is used by omsagent, which is used to authenticate the log analytics service.
*.monitoring.azure.com | HTTPS | 443 | This endpoint is used to send metrics data to Azure Monitor.