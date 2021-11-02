## What is the pricing model for Azure Container Apps?
Please see the Azure Container Apps pricing page: https://aka.ms/containerapps/pricing.

## Does Azure Container Apps provide direct access to the underlying Kubernetes API?
No, there is no access to the Kubernetes API.

## Can I bring my own VNET with Azure Container Apps?
The Azure Container Apps team is actively investing in this scenario.

## Can I set up GitHub Actions to automatically build and deploy my code to Azure Container Apps?
Yes, you can. Using Azure CLI, run `az containerapp github-action -h` to see the options. Using Azure Portal, navigate to the "Continuous deployment" blade under your Container App.