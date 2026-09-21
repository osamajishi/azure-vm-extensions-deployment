# Deploying Software with Azure VM Extensions

This project demonstrates configuring and deploying software extensions to an Azure Windows Server VM post-provisioning[cite: 10, 13]. Specifically, it covers deploying the **Azure Network Watcher Agent** extension and verifying its background service inside the guest OS[cite: 10, 12, 13].

---

## Lab Environment Details
* **Virtual Machine:** VM1 (Windows Server 2019 Datacenter)[cite: 10, 11, 13]
* **Resource Group:** lab-336-2297488-2447a85f[cite: 11]
* **Location:** East US[cite: 11, 13]
* **Public IP:** 40.114.73.10[cite: 12, 13]
* **Virtual Network / Subnet:** `vnet-eastus-1` / `snet-eastus-1` (172.16.0.0/24)[cite: 11, 13]
* **Extension Installed:** `AzureNetworkWatcherExtension` (`Microsoft.Azure.NetworkWatcher.NetworkWatcherAgentWindows`)[cite: 10, 13]

---

## 1. Verified Resource Group Components
The core infrastructure provisioned in the resource group:
* **VM1:** Virtual machine hosting the workload[cite: 11, 13]
* **VM1-ip:** Static Regional Standard Public IP[cite: 11, 13]
* **VM1-nsg:** Network Security Group with RDP (TCP 3389) inbound allowed[cite: 11, 13]
* **vnet-eastus-1:** Virtual network hosting the VM subnet[cite: 11, 13]
* **vm1590:** Network interface associated with VM1[cite: 11, 13]
* **VM1_OsDisk:** 127 GB Standard SSD OS disk[cite: 11, 13]

![Resource Group Resources](resources.png)

---

## 2. Deploying the VM Extension
1. Navigated to **VM1** in the Azure Portal[cite: 10].
2. Under **Settings**, opened **Extensions + applications**[cite: 10].
3. Added the **Network Watcher Agent for Windows** (`AzureNetworkWatcherExtension`)[cite: 10, 13].
4. Monitored installation until the extension status showed **Provisioning succeeded**[cite: 10].

![VM Extensions in Azure Portal](extension.png)

---

## 3. In-Guest Verification via RDP
1. Connected to `VM1` via Remote Desktop using `adminuser@40.114.73.10:3389`[cite: 12, 13].
2. Opened Windows **Services** (`services.msc`)[cite: 12].
3. Confirmed that the **Azure Network Watcher Agent** service was present, configured for **Automatic** startup, and in a **Running** state[cite: 12].

![Azure Network Watcher Agent Windows Service](verify-extension.png)

---

## 4. Deployment Artifacts
* The complete ARM deployment template capturing the VM, networking stack, and VM extension is stored in `template_3.json`[cite: 13].
