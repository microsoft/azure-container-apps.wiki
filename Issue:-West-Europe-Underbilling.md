The Azure Container Apps product team has recently identified an issue where billing data was not being sent for intermittent periods of time which has resulted in underbilling for some apps hosted in Azure Container Apps in West Europe. This issue was fixed November 1, 2023.


To see the impact of the billing fix, follow these steps.

1. Go to your container app in the [Azure Portal](https://portal.azure.com/).

2. In the left hand blade, go to _Diagnose and Solve Problems_.

3. In the search bar under _Container Apps Diagnostics_, enter _West Europe Billing Issue_, and select the detector.

4. The time range will automatically be set to center around the time the billing fix occurred. This will give a view of before and after the fix to see how the emitted amounts have changed with the fix.