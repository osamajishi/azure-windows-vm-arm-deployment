# Deploying a Windows Server Virtual Machine in Azure

## Objective

Deploy a Windows Server 2019 Datacenter virtual machine in East US and verify it is running with its network interface, virtual network, and public IP address. The repository also includes an ARM template, `templates/azuredeploy.json`, defining a network security group, public IP address, virtual network, network interface, and virtual machine.

## Resources Created

- Windows Server 2019 Datacenter virtual machine `MyVm` in East US, Standard B1s
- Virtual network `MyVmVNET` with subnet `MyVmSubnet`
- Network interface `MyVmVMNic` with private IP address `10.0.0.4`
- Public IP address `20.25.39.109`
- ARM template `templates/azuredeploy.json`

## Implementation

### 1. Create the virtual machine

Created `MyVm` with Azure CLI using the Windows Server 2019 Datacenter image and Standard B1s size, with the administrator credentials supplied as variables.

![Create Windows virtual machine](images/01-create-windows-virtual-machine.png)

### 2. Review the virtual machine

Opened `MyVm` in the Azure Portal and confirmed the Running status, Windows Server 2019 Datacenter operating system, Standard B1s size, private IP address `10.0.0.4`, and public IP address `20.25.39.109` on `MyVmVNET/MyVmSubnet`.

![Windows virtual machine overview](images/02-windows-virtual-machine-overview.png)

## Validation

The Azure Portal showed `MyVm` in a Running state in East US, with the agent ready and its network interface bound to the public and private IP addresses.

## Key Learnings

- Creating a Windows Server virtual machine with Azure CLI
- Virtual machine sizing and image selection
- Network interface, subnet, and public IP address configuration
- ARM template structure for network security group, public IP, virtual network, network interface, and virtual machine resources
