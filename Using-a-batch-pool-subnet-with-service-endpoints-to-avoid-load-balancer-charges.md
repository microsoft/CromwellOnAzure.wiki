1. Inside the CoA vnet, create a subnet named batchsubnet with service endpoints for Storage, SQL, and ACR. 

![Screenshot 2023-06-11 150324](https://github.com/microsoft/CromwellOnAzure/assets/2008977/f872bb37-58c4-496f-834b-84637ef696b6)

![serviceendpoints](https://github.com/microsoft/CromwellOnAzure/assets/2008977/7e978d24-a478-49c2-8a9a-30db6925a16e)

2. Run the deployer with --Update and --BatchNodesSubnetId "/subscriptions/${SUBSCRIPTION_ID}/resourceGroups/${RESOURCE_GROUP_NAME}/providers/Microsoft.Network/virtualNetworks/${COA_VNET_NAME}/subnets/batchsubnet"