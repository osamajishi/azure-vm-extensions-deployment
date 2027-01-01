# Deploying the Azure Network Watcher Agent with a VM Extension

## Objective

Deploy the Network Watcher Agent extension to a Windows virtual machine from the Azure Portal and verify the agent service inside the guest operating system.

## Resources Created

- Virtual machine `VM1`, Windows Server 2019 Datacenter, in East US
- Public IP address `VM1-ip` and network security group `VM1-nsg` with RDP allowed on TCP port 3389
- Virtual network `vnet-eastus-1` with subnet `snet-eastus-1` (`172.16.0.0/24`)
- Network interface `vm1590` and 127 GB Standard SSD OS disk
- VM extension `AzureNetworkWatcherExtension`

## Implementation

### 1. Review the deployed resources

Reviewed the resource group to confirm `VM1`, its public IP address, network security group, network interface, OS disk, and virtual network were provisioned in East US.

![Resource group resources](images/01-resource-group-resources.png)

### 2. Deploy the VM extension

Opened Extensions and applications for `VM1`, added the Network Watcher Agent for Windows, and confirmed the extension reached Provisioning succeeded.

![Network Watcher extension](images/02-network-watcher-extension.png)

## Validation

Connected to `VM1` over Remote Desktop and opened Windows Services. The Azure Network Watcher Agent service was present with Automatic startup type and Running status.

![Verify extension service](images/03-verify-extension-service.png)

## Key Learnings

- Deploying software to virtual machines with VM extensions
- Network Watcher Agent installation for network diagnostics
- Verifying extension services inside the guest operating system
