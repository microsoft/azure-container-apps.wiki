## CLI
- CLI shows resource not supported. Run this to workaround
 `az provider register --namespace Microsoft.Web`

- The container arguments (`--environment-variables`, `--image`, `--args`, `--command`) for Container Apps commands (`az containerapp create`, `az containerapp update`) in the Azure CLI assume you are working with a single container. For multiple containers, please supply a YAML configuration of a Container App using the `--yaml` argument.

## VNet Integration 
- We are currently working to document the necessary traffic requirements and firewalls rules for ensuring successful Container Apps deployments into virtual networks with "deny-all" default configuration. We will be documenting known dependencies here until we integrate the full list of egress rules into the Microsoft Docs. 
- Update [March 18, 2022]: We have an initial draft on the outbound dependencies here: [doc](https://github.com/microsoft/azure-container-apps/wiki/Lock-down-VNET-with-Network-Security-Groups-and-Firewall). Please try it out and provide feedback by filing an issue in this repo. 

## Incorrect Secret Values
- Please refer [Reapply your secrets to your Azure Container Apps #114](https://github.com/microsoft/azure-container-apps/issues/114)