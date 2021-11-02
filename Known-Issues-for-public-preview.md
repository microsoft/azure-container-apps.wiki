- CLI shows resource not supported. Run this to workaround
 `az provider register --namespace Microsoft.Web`

- BYO VNET with Azure Container Apps is coming soon, please stay tuned.

- The container arguments (`--environment-variables`, `--image`, `--args`, `--command`) for Container Apps commands (`az containerapp create`, `az containerapp update`) in the Azure CLI assume you are working with a single container. For multiple containers, please supply a YAML configuration of a Container App using the `--yaml` argument.

