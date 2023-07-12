This wiki page provides guidance on how to get a more detailed breakdown of your Azure Container Apps bill using the [Azure Portal](https://portal.azure.com/).

## Steps

1. Navigate to your subscription and click on the **Cost analysis** tab in the left-hand blade.

2. Under **View** select **Daily costs** to get a breakdown of your Azure Subscription's bill by day. 

   <img width="712" alt="Step 2" src="https://github.com/microsoft/azure-container-apps/assets/69606408/b8fc3db2-19f9-4433-96a1-93b5af8345a7">

3. Set the time range to the dates for which you would like to learn more about your bill. Then, select **Add filter**. 

   <img width="617" alt="Step 3" src="https://github.com/microsoft/azure-container-apps/assets/69606408/f7ea274c-741c-44ca-90aa-a8d4e78100d3">

4. In the dropdown menu, select **Resource** and then select your Container Apps resource. Select the green checkmark to confirm your filter.

   <img width="628" alt="Step 4" src="https://github.com/microsoft/azure-container-apps/assets/69606408/358e0073-b1fa-4a82-be12-230eba8300db">

5. In the graph, select group by **Meter**. This will show the breakdown of your Azure Container Apps resource’s bill by meters such as vCPU and memory.

   <img width="770" alt="Step 5" src="https://github.com/microsoft/azure-container-apps/assets/69606408/05bf868d-ca3c-4e20-9695-fe7a02a3c141">

6. You can now add additional filters to understand more about how your container apps are being billed by meter. For example, to understand how your container app is being billed for active vCPU, add filter, select **Meter** from the dropdown, and select **Standard vCPU Active Usage**.

   <img width="772" alt="Step 6" src="https://github.com/microsoft/azure-container-apps/assets/69606408/b9ddde90-0867-4229-be87-9a7ca09c9d0e">

