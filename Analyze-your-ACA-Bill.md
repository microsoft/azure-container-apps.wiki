This wiki page provides guidance on how to get a more detailed breakdown of your Azure Container Apps bill using the [Azure Portal](https://portal.azure.com/).

## Steps

1. Navigate to your subscription and click on the **Cost analysis** tab in the left-hand blade.

2. Under **View** select **Daily costs** to get a breakdown of your Azure Subscription's bill by day. 

   <img width="717" alt="Step 2" src="https://github.com/microsoft/azure-container-apps/assets/69606408/960afa36-edf2-4a65-94ec-d22b98120d5b">

3. Set the time range to the dates for which you would like to learn more about your bill. Then, select **Add filter**. 

   <img width="614" alt="Step 3" src="https://github.com/microsoft/azure-container-apps/assets/69606408/2cf7cf81-c859-4b5a-a29e-5f248220cb03">

4. In the dropdown menu, select **Resource** and then select your Container Apps resource. Select the green checkmark to confirm your filter.

   <img width="768" alt="Step 4" src="https://github.com/microsoft/azure-container-apps/assets/69606408/2c0de948-485d-401e-bbe2-fe94743f2c7b">

5. In the graph, select group by **Meter**. This will show the breakdown of your Azure Container Apps resource’s bill by meters such as vCPU and memory.

   <img width="773" alt="Step 5" src="https://github.com/microsoft/azure-container-apps/assets/69606408/5fe7d976-c85b-4cb3-bb54-2f8c25e904ee">

6. You can now add additional filters to understand more about how your container apps are being billed by meter. For example, to understand how your container app is being billed for active vCPU, add filter, select **Meter** from the dropdown, and select **Standard vCPU Active Usage**.

   <img width="772" alt="Step 6" src="https://github.com/microsoft/azure-container-apps/assets/69606408/580e6acd-dbaa-4040-ac42-cb1d01923eb5">


