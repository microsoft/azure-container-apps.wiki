Q: How to create a private ACA environment and protect the ingress with Azure Front Door?

A: 

**Step 1:** Create an ACA environment with your own custom vnet.

<img width="737" alt="image" src="https://user-images.githubusercontent.com/17064840/202316788-7a396c8e-aa33-46cd-b025-ce2ef4b97446.png">

**Step 2:** Create a Private Link to the private LB in the environment `MC_` resource group and don't forget to approve the connection in the Private Link resource.

<img width="784" alt="image" src="https://user-images.githubusercontent.com/17064840/202317267-559ab5a4-cb5b-4f63-a29a-bdbac2212cf9.png">

**Step 3:** Create AFD and connect to the ACA environment and Private Link. Make sure the `Origin type` is `Custom` and the `Origin host name` is the app FQDN.

<img width="784" alt="image" src="https://user-images.githubusercontent.com/17064840/202317986-e644f853-07f8-48d2-855b-b5cf75dd42bf.png">




