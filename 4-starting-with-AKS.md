# create aks cluster

```
az aks create -g Ponsandbox -n aks --node-count 2 --generate-ssh-keys
```

```
ponjagannath [ ~ ]$ az aks create -g Ponsandbox -n aks --node-count 2 --generate-ssh-keys
SSH key files '/home/ponjagannath/.ssh/id_rsa' and '/home/ponjagannath/.ssh/id_rsa.pub' have been generated under ~/.ssh to allow SSH access to the VM. If using machines without permanent storage like Azure Cloud Shell without an attached file share, back up your keys to a safe location
Resource provider 'Microsoft.ContainerService' used by this operation is not registered. We are registering for you.
Registration succeeded.
{
  "aadProfile": null,
  "addonProfiles": null,
  "agentPoolProfiles": [
    {
      "availabilityZones": null,
      "count": 2,
      "creationData": null,
      "currentOrchestratorVersion": "1.25.6",
      "enableAutoScaling": false,
      "enableEncryptionAtHost": false,
      "enableFips": false,
      "enableNodePublicIp": false,
      "enableUltraSsd": false,
      "gpuInstanceProfile": null,
      "hostGroupId": null,
      "kubeletConfig": null,
      "kubeletDiskType": "OS",
      "linuxOsConfig": null,
      "maxCount": null,
      "maxPods": 110,
      "minCount": null,
      "mode": "System",
      "name": "nodepool1",
      "nodeImageVersion": "AKSUbuntu-2204gen2containerd-202306.19.0",
      "nodeLabels": null,
      "nodePublicIpPrefixId": null,
      "nodeTaints": null,
      "orchestratorVersion": "1.25.6",
      "osDiskSizeGb": 128,
      "osDiskType": "Managed",
      "osSku": "Ubuntu",
      "osType": "Linux",
      "podSubnetId": null,
      "powerState": {
        "code": "Running"
      },
      "provisioningState": "Succeeded",
      "proximityPlacementGroupId": null,
      "scaleDownMode": null,
      "scaleSetEvictionPolicy": null,
      "scaleSetPriority": null,
      "spotMaxPrice": null,
      "tags": null,
      "type": "VirtualMachineScaleSets",
      "upgradeSettings": {
        "maxSurge": null
      },
      "vmSize": "Standard_DS2_v2",
      "vnetSubnetId": null,
      "workloadRuntime": null
    }
  ],
  "apiServerAccessProfile": null,
  "autoScalerProfile": null,
  "autoUpgradeProfile": null,
  "azureMonitorProfile": null,
  "azurePortalFqdn": "aks-ponsandbox-57c961-3q5nua5o.portal.hcp.eastus.azmk8s.io",
  "currentKubernetesVersion": "1.25.6",
  "disableLocalAccounts": false,
  "diskEncryptionSetId": null,
  "dnsPrefix": "aks-Ponsandbox-57c961",
  "enablePodSecurityPolicy": null,
  "enableRbac": true,
  "extendedLocation": null,
  "fqdn": "aks-ponsandbox-57c961-3q5nua5o.hcp.eastus.azmk8s.io",
  "fqdnSubdomain": null,
  "httpProxyConfig": null,
  "id": "/subscriptions/57c961b6-83e6-4905-b888-768114ef9a75/resourcegroups/Ponsandbox/providers/Microsoft.ContainerService/managedClusters/aks",
  "identity": {
    "principalId": "40542158-e9a0-4b62-a43b-557b2ed98b78",
    "tenantId": "c95af50c-5739-4b14-b695-c86cb211e08e",
    "type": "SystemAssigned",
    "userAssignedIdentities": null
  },
  "identityProfile": {
    "kubeletidentity": {
      "clientId": "67ae422d-15fd-4e0f-8cb1-570b7af0228a",
      "objectId": "08ee7fff-57c0-49d6-a9b8-24f5dc66b7e1",
      "resourceId": "/subscriptions/57c961b6-83e6-4905-b888-768114ef9a75/resourcegroups/MC_Ponsandbox_aks_eastus/providers/Microsoft.ManagedIdentity/userAssignedIdentities/aks-agentpool"
    }
  },
  "kubernetesVersion": "1.25.6",
  "linuxProfile": {
    "adminUsername": "azureuser",
    "ssh": {
      "publicKeys": [
        {
          "keyData": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCXPYI2T4X2EdigDGwfpYpFK5+3exNc6VJPkCEoke3GVvfzCNqDmBEQlWmIm/mFG4YZ/xUAcPg+bE8BLMbNPETF2XNB/FYUHCmHYs8ju5QFBUgE6l7cwmvLiTUwQuLYqBRW4+xZ800k20VuRajFaj4EsDkZBi3qEmynevRDWJWLZahLjemH00cNqjAUuPmyN5uZmsGXKGk7CUuEJ1ur3dgkYXHkq5uDhRdpM7xkJdZPkCZvpAKZzUJjDGm0jZ5Zm9Sw2JPeTzsy6gfCF4oKY1qVPVO5qFpFdXrMFRu3/h0tpX5EomsqKFo/tl/rag/FA/KLAi6ir//eAVbV7QGNA4E1"
        }
      ]
    }
  },
  "location": "eastus",
  "maxAgentPools": 100,
  "name": "aks",
  "networkProfile": {
    "dnsServiceIp": "10.0.0.10",
    "ipFamilies": [
      "IPv4"
    ],
    "loadBalancerProfile": {
      "allocatedOutboundPorts": null,
      "effectiveOutboundIPs": [
        {
          "id": "/subscriptions/57c961b6-83e6-4905-b888-768114ef9a75/resourceGroups/MC_Ponsandbox_aks_eastus/providers/Microsoft.Network/publicIPAddresses/ad02cf9d-1f0c-462b-b264-e33ecad9df61",
          "resourceGroup": "MC_Ponsandbox_aks_eastus"
        }
      ],
      "enableMultipleStandardLoadBalancers": null,
      "idleTimeoutInMinutes": null,
      "managedOutboundIPs": {
        "count": 1,
        "countIpv6": null
      },
      "outboundIPs": null,
      "outboundIpPrefixes": null
    },
    "loadBalancerSku": "Standard",
    "natGatewayProfile": null,
    "networkDataplane": null,
    "networkMode": null,
    "networkPlugin": "kubenet",
    "networkPluginMode": null,
    "networkPolicy": null,
    "outboundType": "loadBalancer",
    "podCidr": "10.244.0.0/16",
    "podCidrs": [
      "10.244.0.0/16"
    ],
    "serviceCidr": "10.0.0.0/16",
    "serviceCidrs": [
      "10.0.0.0/16"
    ]
  },
  "nodeResourceGroup": "MC_Ponsandbox_aks_eastus",
  "oidcIssuerProfile": {
    "enabled": false,
    "issuerUrl": null
  },
  "podIdentityProfile": null,
  "powerState": {
    "code": "Running"
  },
  "privateFqdn": null,
  "privateLinkResources": null,
  "provisioningState": "Succeeded",
  "publicNetworkAccess": null,
  "resourceGroup": "Ponsandbox",
  "securityProfile": {
    "azureKeyVaultKms": null,
    "defender": null,
    "imageCleaner": null,
    "workloadIdentity": null
  },
  "servicePrincipalProfile": {
    "clientId": "msi",
    "secret": null
  },
  "sku": {
    "name": "Base",
    "tier": "Free"
  },
  "storageProfile": {
    "blobCsiDriver": null,
    "diskCsiDriver": {
      "enabled": true
    },
    "fileCsiDriver": {
      "enabled": true
    },
    "snapshotController": {
      "enabled": true
    }
  },
  "supportPlan": "KubernetesOfficial",
  "systemData": null,
  "tags": null,
  "type": "Microsoft.ContainerService/ManagedClusters",
  "windowsProfile": null,
  "workloadAutoScalerProfile": {
    "keda": null
  }
}
```

