The Azure Container Apps product team has recently identified an issue where billing data was not being sent for intermittent periods of time which has resulted in underbilling for some apps hosted in Azure Container Apps in West Europe. This issue was fixed November 1, 2023.


To see the impact of the billing fix, follow these steps.

1. Go to your container app in the [Azure Portal](https://portal.azure.com/).

2. In the left hand blade, go to _Diagnose and Solve Problems_.

3. In the search bar under _Container Apps Diagnostics_, enter _Usage Quantity With Replicas_, and select the detector.

4. Set the start date of the time range to Nov 3rd, 2023 12:00 UTC. This will give a view of before and after the fix to see how the emitted amounts have changed with the fix as the detector shows 1 week up to the start date provided.