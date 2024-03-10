The Cromwell on Azure deployer allows you to customize your configuration.  Below is a list of all command-line options.  If you don't see one you need, please create a new GitHub issue in this repository.

Location in source:
https://github.com/microsoft/CromwellOnAzure/blob/5985f86652423fea1398b3614af2eb5319966c80/src/deploy-cromwell-on-azure/Configuration.cs#L32

Required:

| Name                          | Default value                                    |
|-------------------------------|--------------------------------------------------|
| MainIdentifierPrefix        | coa                                            |
| SubscriptionId               |                                               |
| RegionName                  |                                                |
| HelmBinaryPath                | If Windows: C:\ProgramData\chocolatey\bin\helm.exe <br> If Unix-like: /usr/local/bin/helm |

Optional:
| Name                          | Default value                                    |
|-------------------------------|--------------------------------------------------|
| MainIdentifierPrefix        | coa                                            |
| SubscriptionId     vvv        |                                               |
| RegionNamevvvvv               |                                                |
| AzureCloudName                | AzureCloud                                       |
| ResourceGroupName             |                                                  |
| IdentityResourceId            |                                                  |
| BatchAccountName              |                                                  |
| StorageAccountName            |                                                  |
| LogAnalyticsArmId             |                                                  |
| ApplicationInsightsAccountName|                                                  |
| KeyVaultName                  |                                                  |
| VnetAddressSpace              | 10.1.0.0/16                                      |
| VmSubnetAddressSpace          | 10.1.0.0/24                                      |
| PostgreSqlSubnetAddressSpace  | 10.1.1.0/24                                      |
| KubernetesServiceCidr         | 10.1.4.0/22                                      |
| KubernetesDnsServiceIP        | 10.1.4.10                                        |
| KubernetesDockerBridgeCidr    | 172.17.0.1/16                                    |
| BatchNodesSubnetAddressSpace  | 10.1.128.0/17                                    |
| VnetResourceGroupName         |                                                  |
| VnetName                      |                                                  |
| SubnetName                    |                                                  |
| VmSubnetName                  |                                                  |
| PostgreSqlSubnetName          |                                                  |
| BatchSubnetName               |                                                  |
| BatchNodesSubnetId            |                                                  |
| DisableBatchNodesPublicIpAddress|                                                  |
| PrivateNetworking             |                                                  |
| BatchPrefix                   |                                                  |
| AksClusterName                |                                                  |
| AksCoANamespace               | coa                                              |
| ManualHelmDeployment          |                                                  |
| AksPoolSize                   | 2                                                |
| CrossSubscriptionAKSDeployment|                                                  |
| Silent                        |                                                  |
| DeleteResourceGroupOnFailure  |                                                  |
| DebugLogging                  | false                                            |
| Update                        | false                                            |
| CromwellVersion               |                                                  |
| TesImageName                  |                                                  |
| TriggerServiceImageName       |                                                  |
| SkipTestWorkflow              | false                                            |
| Tags                          |                                                  |
| PostgreSqlServerName          |                                                  |
| PostgreSqlServerNameSuffix    |                                                  |
| PostgreSqlServerPort          | 5432                                             |
| PostgreSqlServerSslMode       | VerifyFull                                       |
| ContainersToMountPath         |                                                  |
| AadGroupIds                   |                                                  |
