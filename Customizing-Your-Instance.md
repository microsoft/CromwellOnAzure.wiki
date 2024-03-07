
## Customizing Your Instance
#### Issues Addressed
   * How can I [customize my Cromwell on Azure deployment?](#customize-your-cromwell-on-azure-deployment)
   * How can I [use a specific Cromwell image version?](#use-a-specific-cromwell-version)
   * How do I [use input data files for my workflows from a different Azure Storage account](#use-input-data-files-from-an-existing-azure-storage-account-that-my-lab-or-team-is-currently-using) that my lab or team is currently using?
   * Can I connect a different [batch account with previously increased quotas](#use-a-batch-account-for-which-i-have-already-requested-or-received-increased-cores-quota-from-azure-support) to run my workflows?
   * How can I [use private Docker containers for my workflows?](#use-private-docker-containers-hosted-on-azure)
   * A lot of tasks for my workflows run longer than 24 hours and have been randomly stopped. How can I [run all my tasks on dedicated batch VMs?](#configure-my-cromwell-on-azure-instance-to-always-use-dedicated-batch-vms-to-avoid-getting-preempted)
   * Can I get [direct access to Cromwell's REST API?](#access-the-cromwell-rest-api-directly-from-linux-host-vm)

***

### Connect to the host VM that runs all the Docker containers
To get logs from all the Docker containers or to use the Cromwell REST API endpoints, you may want to connect to the Linux host VM. At installation, a user is created to allow managing the host VM with username "vmadmin". The password is randomly generated and shown during installation. If you need to reset your VM password, you can do this using the Azure Portal or by following these [instructions](https://docs.microsoft.com/en-us/azure/virtual-machines/troubleshooting/reset-password).

![Reset password](https://github.com/microsoft/CromwellOnAzure/blob/main/docs/screenshots/resetpassword.PNG)

Starting with Release 3.0, unless you used the `--KeepSshPortOpen true` deployer option, in order to connect you can either
1. Enable and use the Azure-provided `just-in-time` feature (if that option is available to you in your subscription and for the host VM) OR
2. Change the `Action` of the `SSH` inbound security rule on the network security group in the VM's resource group from `Deny` to `Allow`. Be sure to switch it back to `Deny` when you log out.

To connect to your host VM, you can either
1. Construct your ssh connection string if you have the VM name `ssh vmadmin@<hostname>` OR
2. Navigate to the Connect button on the Overview blade of your Azure VM instance, then copy the ssh connection string.

Paste the ssh connection string in a command line, PowerShell, or terminal application to log in.

![Connect with SSH](https://github.com/microsoft/CromwellOnAzure/blob/main/docs/screenshots/connectssh.PNG)

### Customize your Cromwell on Azure deployment
Before deploying, you can choose to customize some input parameters to use existing Azure resources. Example:

```
.\deploy-cromwell-on-azure.exe --SubscriptionId <Your subscription ID> --RegionName <Your region> --MainIdentifierPrefix <Your string> --VmSize "Standard_D2_v2"
```

Here is the summary of common configuration parameters:

Configuration   parameter | Has default | Validated | Used by update | Comment
-- | -- | -- | -- | --
string   SubscriptionId | N | Y | Y | Azure Subscription Id - Always required.
string   RegionName | N | Y | N | Azure region name to deploy to - Required for new install.
string   MainIdentifierPrefix = "coa" | Y | Y | N | Prefix for all resources to be deployed - Required to deploy but defaults to "coa".
string   VmOsProvider = "Canonical" | Y | N | N | OS Provider VM to use as the host - Not required and defaults to Ubuntu.
string   VmOsName = "UbuntuServer" | Y | N | N | OS Name of the VM to use as the host - Not required and defaults to UbuntuServer.
string   VmOsVersion = "18.04-LTS" | Y | N | N | OS Version of the Linux Ubuntu VM to use as the host - Not required and defaults to Ubuntu 18.04 LTS.
string   VmSize   = "Standard_D3_v2" | Y | N | N | VM size of the Linux Ubuntu VM to use as the host - Not required and defaults to [Standard_D3_v2](https://docs.microsoft.com/en-us/azure/cloud-services/cloud-services-sizes-specs#dv2-series).
string   VmUsername = "vmadmin"; | Y | N | Y | Username created on Cromwell on Azure Linux host - Not required and defaults to "vmadmin".
string   VmPassword | Y | N | Y | Required for update.
string   VnetResourceGroupName | Y | Y | N | Available starting version 2.1. The resource group name of the specified virtual network to use - Not required, generated automatically if not provided. If specified, VnetName and SubnetName must be provided.
string   VnetName | Y | Y | N | Available starting version 2.1. The name of the specified virtual network to use - Not required, generated automatically if not provided. If specified, VnetResourceGroupName and SubnetName must be provided.
string   SubnetName | Y | Y | N | Available starting version 2.1. The subnet name of the specified virtual network to use - Not required, generated automatically if not provided. If specified, VnetResourceGroupName and VnetName must be provided.
string   VmSubnetName | Y | Y | N | Available starting version 3.1. The subnet name of the specified virtual network to use for the VM. If specified, VnetResourceGroupName, VnetName, and PostgreSqlSubnetName  must be provided.
string   PostgreSqlSubnetName  | Y | Y | N | Available starting version 3.1. The subnet name of the specified virtual network to use for the Azure PostgreSQL database. If specified, VnetResourceGroupName, VnetName, and VmSubnetName must be provided.
string   ResourceGroupName | Y | Y | Y | Required for update.   If provided for new Cromwell on Azure deployment, it must already exist.
string   BatchAccountName | Y | N | N | The name of the Azure Batch Account to use ; must be in the SubscriptionId and RegionName provided - Not required, generated automatically if not provided.
string   StorageAccountName | Y | N | N | The name of the Azure Storage Account to use ; must be in the SubscriptionId provided - Not required, generated automatically if not provided.
string   NetworkSecurityGroupName | Y | N | N | The name of the Network Security Group to use; must be in the SubscriptionId provided - Not required, generated automatically if not provided.
string   CosmosDbAccountName | Y | N | N | The name of the Cosmos Db Account to use; must be in the SubscriptionId provided - Not required, generated automatically if not provided.
string   ApplicationInsightsAccountName | Y | N | N | The name of the Application Insights Account to use; must be in the SubscriptionId provided - Not required, generated automatically if not provided.
string   VmName | Y | N | Y | Name of the VM host that is part of the Cromwell on Azure deployment to update - Required for update if multiple VMs exist in the resource group.
string   CromwellVersion | Y | N | Y | Cromwell version to use.
bool     SkipTestWorkflow = false; | Y | Y | Y | Set to true to skip running the default [test workflow](../README.md/#Hello-World-WDL-test).
bool     Update =   false; | Y | Y | Y | Set to true if you want to update your existing Cromwell on Azure deployment to the latest version. Required for update.
bool     PrivateNetworking = false; | Y | Y | N | Available starting version 2.2. Set to true to create the host VM without public IP address. If set, VnetResourceGroupName, VnetName and SubnetName must be provided (and already exist). The deployment must be initiated from a machine that has access to that subnet.
bool     KeepSshPortOpen =   false; | Y | Y | Y | Available starting version 3.0. Set to true if you need to keep the SSH port accessible on the host VM while deployer is not running (not recommended).
string   LogAnalyticsArmId | Y | N | N | Arm resource id for an exising Log Analytics workspace, workspace is used for App Insights - Not required, a workspace will be generated automatically if not provided.
bool     UseAks =   false; | Y | N | N | Uses Azure Kubernetes Service rather than a VM to run the CoA system services Cromwell/TES/TriggerService.
string   AksClusterName | Y | Y | N | Cluster name of existing Azure Kubernetes Service cluster to use rather than provisioning a new one.
string   AksCoANamespace = "coa" | Y | N | N | Kubernetes namespace.
bool     ManualHelmDeployment | Y | N | N | For use if user doesn't have direct access to existing AKS cluster.
string   HelmBinaryPath = "C:\\ProgramData\\chocolatey\\bin\\helm.exe" | Y | N | N | Path to helm binary for AKS deployment.
int      AksPoolSize = 2 | Y | N | N | Size of AKS node pool, two nodes are recommended for reliability, however a minimum of one can be used to save COGS.
bool DebugLogging = false | Y | N | N | Prints all log information.
string PostgreSqlServerName | Y | Y | N | Name of existing postgresql server.
bool UsePostgreSqlSingleServer = false | Y | N | N | Use Postgresql single server rather than flexi servers, only recommended if you need to use private endpoints.
string KeyVaultName | Y | Y | N | Name of an existing key vault.
bool CrossSubscriptionAKSDeployment | Y | N | N | AKS cluster is in a different subscription than the storage account, so a keyvault and storage key will be used for storage auth for AKS.
string   BatchPrefix | Y | Y | N | An identifier used as part of the prefix for batch pool and job names. Used to enable sharing batch accounts.
string AadGroupIds | Y | N | N | This flag sets an AAD group to be used when authenticating to the AKS cluster. This is not required but considered a best practice if users will be directly connecting to the cluster to troubleshoot. See: https://learn.microsoft.com/en-us/azure/aks/operator-best-practices-identity#use-azure-active-directory-azure-ad 
string AzureCloudName | Y | Y | N | Sets the Azure cloud to configure CoA with.  Options are "AzureCloud" (default), "AzureUSGovernment", "AzureChinaCloud" 
string IdentityResourceId | Y | N | N | Allows you to use a pre-existing user-assigned managed identity, by specifying it's resource ID, like "/subscriptions/12345678-abcd-1234-efgh-ijklmnopqrst/resourcegroups/example-rg/providers/Microsoft.ManagedIdentity/userAssignedIdentities/example-identity"

The following are more advanced configuration parameters:

Configuration   parameter | Has default | Validated | Used by update | Comment
-- | -- | -- | -- | --
string   VnetAddressSpace = "10.1.0.0/16" | Y | N | N | Total address space for CoA vnet.
string   VmSubnetAddressSpace = "10.1.0.0/24" | Y | N | N | Address space for compute, VM or AKS.
string   KubernetesServiceCidr = "10.1.4.0/22" | Y | N | N | Address space for kubernetes system services, must not overlap with any subnets.
string   KubernetesDnsServiceIP = "10.1.4.10" | Y | N | N | Kubernetes DNS service IP Address.
string   KubernetesDockerBridgeCidr = "172.17.0.1/16" | Y | N | N | Kubernetes dock bridge Cidr.

### Use a specific Cromwell version
#### Before deploying Cromwell on Azure
To choose a specific Cromwell version, you can specify the version as a configuration parameter before deploying Cromwell on Azure. Here is an example:

```
.\deploy-cromwell-on-azure.exe --SubscriptionId <Your subscription ID> --RegionName <Your region> --MainIdentifierPrefix <Your string> --CromwellVersion 53
```

This version will persist through future updates until you set it again or revert to the default behavior by specifying `--CromwellVersion ""`. See note below.

#### After Cromwell on Azure has been deployed
After deployment, you can still change the Cromwell docker image version being used.

**Cromwell on Azure version 2.x**

Run the deployer in update mode and specify the new Cromwell version.
```
.\deploy-cromwell-on-azure.exe --Update true --SubscriptionId <Your subscription ID> --ResourceGroupName <Your RG> --VmPassword <Your VM password> --CromwellVersion 54
```

The new version will persist through future updates until you set it again.
To revert to the default Cromwell version that is shipped with each deployer version, specify `--CromwellVersion ""`.
Be aware of compatibility issues if downgrading the version.
The default version is listed [here](../src/deploy-cromwell-on-azure/scripts/env-03-external-images.txt).

**Cromwell on Azure version 1.x**

[Log on to the host VM](#Connect-to-the-host-VM-that-runs-all-the-docker-containers) using the ssh connection string as described in the instructions. Replace image name with the tag of your choice for the "cromwell" service in the `docker-compose.yml` file.<br/>

```
cd /data/cromwellazure/
sudo nano docker-compose.yml
# Modify the cromwell service image name and save the file
```

For these changes to take effect, be sure to restart your Cromwell on Azure VM through the Azure Portal UI or run `sudo reboot`. or run `sudo reboot`. You can also restart the docker containers.

### Use input data files from an existing Azure storage account that my lab or team is currently using

##### If the VM can be granted 'Contributor' access to the storage account:

1. [Add the VM identity as a Contributor](/README.md/#Connect-to-existing-Azure-resources-I-own-that-are-not-part-of-the-Cromwell-on-Azure-instance-by-default) to the Storage Account via Azure Portal or Azure CLI.<br/>

2. Navigate to the "configuration" container in the default storage account. Replace the values below with your Storage Account and Container names and add the line to the end of the `containers-to-mount` file:
    ```
    /yourstorageaccountname/yourcontainername
    ```
3. Save the changes and restart the VM

##### If the VM cannot be granted Contributor access to the storage account:
This is applicable if the VM and storage account are in different Azure tenants, or if you want to use SAS token anyway for security reasons

1. Add a [SAS URL for your desired container](https://docs.microsoft.com/en-us/azure/storage/common/storage-sas-overview) to the end of the `containers-to-mount` file. The SAS token can be at the account or container level and may be read-only or read-write depending on the usage.
    ```
    https://<yourstorageaccountname>.blob.core.windows.net/<yourcontainername>?<sastoken>
    ```

2. Save the changes and restart the VM

In both cases, the specified containers will be mounted as `/yourstorageaccountname/yourcontainername/` on the Cromwell server. You can then use `/yourstorageaccountname/yourcontainername/path` in the trigger, WDL, CWL, inputs and workflow options files.

### Use a batch account for which I have already requested or received increased cores quota from Azure Support
[Log on to the host VM](#Connect-to-the-host-VM-that-runs-all-the-docker-containers) using the ssh connection string as described in the instructions.

**Cromwell on Azure version 2.x**

Replace `BatchAccountName` variable in the `env-01-account-names.txt` file with the name of the desired batch account and save your changes.<br/>

```
cd /data/cromwellazure/
sudo nano env-01-account-names.txt
# Modify the BatchAccountName to your Batch Account name and save the file
```

**Cromwell on Azure version 1.x**

Replace `BatchAccountName` environment variable for the "tes" service in the `docker-compose.yml` file with the name of the desired batch account and save your changes.<br/>

```
cd /data/cromwellazure/
sudo nano docker-compose.yml
# Modify the BatchAccountName to your Batch Account name and save the file
```

To allow the host VM to use a batch account, [add the VM identity as a Contributor](../README.md/#Connect-to-existing-Azure-resources-I-own-that-are-not-part-of-the-Cromwell-on-Azure-instance-by-default) to the Azure batch account via Azure Portal or Azure CLI.<br/>
To allow the host VM to read prices and information about types of machines available for the batch account, [add the VM identity as a Billing Reader](../README.md/#Connect-to-existing-Azure-resources-I-own-that-are-not-part-of-the-Cromwell-on-Azure-instance-by-default) to the subscription with the configured Batch Account.

For these changes to take effect, be sure to restart your Cromwell on Azure VM through the Azure Portal UI or run `sudo reboot`. or run `sudo reboot`.

### Use private Docker containers hosted on Azure
Cromwell on Azure supports private Docker images for your WDL tasks hosted on [Azure Container Registry or ACR](https://docs.microsoft.com/en-us/azure/container-registry/). You can choose between two access modes for authenticating to your Azure Container Registry (ACR). 
1. Enabling anonymous pull access to your ACR (the easiest way to get started)
2. Setting up authentication using the Cromwell on Azure managed identity

#### (1) Enabling public access to your ACR
Cromwell on Azure will pull your images via anonymous pull access, see [Make your container registry content publicly available](https://learn.microsoft.com/en-us/azure/container-registry/anonymous-pull-access) for more information. To enable this for your CoA deployment:
1. Ensure you are logged into the Azure cli, `az login` or `az login --tenant mytenant.domain.name`
2. Enable anonymous pull access for each ACR you need CoA to access, `az acr update --name myACRName --anonymous-pull-enabled`

#### (2) Setting up authentication to your ACR using the CoA managed identity
Cromwell on Azure will authenticate access to your ACR using its managed identity. Note that as of CoA <4.3/4.4 CoA will use a docker-in-docker mode to run your docker images so you will need to supply a deployment parameter to update your CoA deployment. This requirement is likely to go away in future versions of CoA. Before beginning note your CoA managed name. The managed identity is the resource created in your CoA deployment. If you want multiple CoA deployments to access your ACR you will need to repeat these steps for each CoA deployment/each ACR you want access to.

1. Add the CoA managed identity to your Azure Container Registry. See this tutorial for how to perform role assignments, [Assign Azure roles using the Azure portal](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal). You can do this in the Azure Portal or via the Azure CLI. The steps here are roughly:
    1. Go to the Azure Container Registry in the Azure Portal
    2. Select `Access control (IAM)` and click `Add`, `Add role assignment`
    3. Select `Contributor` from the `Privileged administrator roles` (note the default is `Job function roles`, so you won't see `Contributor`)
    4. Hit next and then click `Select members` and add the name of your managed identity
    5. Click next and make sure that you are able to successfully add the managed identity as a `Contributor`
2. Go to your ACR in the Auzre Portal and select `Access keys` (under Settings). And make sure `Admin user` is set to "Enabled"
3. Next you will need to add a default docker image to run your docker images in. This is a bit of a hold over, but if this is not done you may see errors such as `/usr/local/bin/docker-entrypoint.sh: exec: line 61: /bin/bash: not found` when you attempt to run your jobs.
    1. Create the docker image from [CoA dockerfile](https://github.com/microsoft/CromwellOnAzure/blob/main/src/deploy-cromwell-on-azure/samples/docker-dockerfile)
    2. Upload the generated docker image to your private ACR. Make a note of the image name, it should be of the form `{acr_hostname}.azurecr.io/{image_name}`
    3. Run the CoA deployer with `--update true --DockerInDockerImageName {acr_hostname}.azurecr.io/{image_name}`. This should configure your CoA instance to use this default docker image. 
    4. You can validate that this worked by going to the `tes` kubernettes workload, looking for the value of `NodeImages__Docker` in your YAML. Or you can retrieve this value by first setting up your kubectl environment (see [here](https://github.com/microsoft/CromwellOnAzure/wiki/Cromwell-on-AKS-Instructions-and-Troubleshooting#logs-and-troubleshooting)), and then running `kubectl get deployment.apps tes -n coa -o yaml | grep -A 1 NodeImages__Docker` which should give you something like:
```bash
        - name: NodeImages__Docker
          value: cromwellonazuretestacr.azurecr.io/docker/docker:01
```

### Configure my Cromwell on Azure instance to always use dedicated batch VMs to avoid getting preempted
By default, your workflows will run on low priority Azure batch nodes.<br/>

If you prefer to use dedicated Azure Batch nodes for all tasks, do the following:

**Cromwell on Azure version 2.x**

In file `cromwell-application.conf`, in the `configuration` container in the default storage account, in backend section, change `preemptible: true` to `preemptible: false`. Save your changes and restart the VM.<br/>

Note that you can override this setting for each task individually by setting the `preemptible` boolean flag to `true` or `false` in the "runtime" attributes section of your task.

**Cromwell on Azure version 1.x**

[Log on to the host VM](#Connect-to-the-host-VM-that-runs-all-the-docker-containers) using the ssh connection string as described in the instructions.  Change the `UsePreemptibleVmsOnly` environment variable for the "tes" service to "false" in the `docker-compose.yml` file and save your changes.<br/>

```
cd /data/cromwellazure/
sudo nano docker-compose.yml
# Modify UsePreemptibleVmsOnly to false and save the file
```

For these changes to take effect, be sure to restart your Cromwell on Azure VM through the Azure Portal UI or run `sudo reboot`.

### Access the Cromwell REST API directly from Linux host VM
Cromwell is run in server mode on the Linux host VM. After [logging in to the host VM](#Connect-to-the-host-VM-that-runs-all-the-docker-containers), it can be accessed via curl as described below:

***Get all workflows***<br/>

`curl -X GET "http://localhost:8000/api/workflows/v1/query" -H  "accept: application/json"`<br/>

***Get specific workflow's status by id***<br/>
`curl -X GET "http://localhost:8000/api/workflows/v1/{id}/status" -H  "accept: application/json"`<br/>

***Get call-caching difference between two workflow calls***<br/>
`curl -X GET "http://localhost:8000/api/workflows/v1/callcaching/diff?workflowA={workflowId1}&callA={workflowName.callName1}&workflowB={workflowId2}&callB={workflowName.callName2}" -H  "accept: application/json"`<br/>

You can perform other Cromwell API calls following a similar pattern. To see all available API endpoints, see Cromwell's REST API [here](https://cromwell.readthedocs.io/en/stable/api/RESTAPI/)


