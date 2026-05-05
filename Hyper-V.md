# Microsoft Hyper-V
Hyper-V is Microsoft’s **native virtualization platform** that lets you run multiple **virtual machines (VMs)** on a single physical server (called the host). Each VM behaves like a separate computer with its own OS, CPU, RAM, disk, and network.

## Key concepts:
* Host: Physical machine where Hyper-V is installed
* Guest VM: Virtual machine (e.g., Windows Server, Linux)
* Virtual Switch: Provides network connectivity to VMs
* VHD/VHDX: Virtual hard disk files
* Checkpoints (Snapshots): Save VM state for rollback

## Why use Hyper-V?
* Run multiple servers on one machine
* Safe testing environment (like your AD lab setup)
* Isolation between applications
* Easy backup and restore

## Step-by-Step: Install Windows Server on Hyper-V
### Step 1: Enable Hyper-V (if not already)
On Windows Server or Windows 10/11 Pro:
`Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart`
### Step 2: Open Hyper-V Manager
* Press Start → Search “Hyper-V Manager”
* Launch it

### Step 3: Create Virtual Switch (Network Setup)
Before creating VM:
1. In Hyper-V Manager → Click Virtual Switch Manager
1. Select External Network
1. Choose your physical network adapter
1. Click Apply → OK
This allows VM to access network/internet.

### Step 4: Create New Virtual Machine
In Hyper-V Manager → Right-click your server → New → Virtual Machine
Click Next

Configure:

1. Name and Location

Name: WinServer-VM
Choose custom location (optional)

2. Generation

Choose:
Generation 2 (recommended, supports UEFI, newer OS)
Use Gen1 only for legacy OS

3. Memory

Assign RAM (minimum 2 GB, recommended 4 GB+)
Enable Dynamic Memory (optional)

4. Networking

Select the Virtual Switch created earlier

5. Virtual Hard Disk

Size: Minimum 40 GB (recommended 60–100 GB)

6. Installation Options

Select:
Install from bootable image file (ISO)
Browse Windows Server ISO

### Step 5: Start VM and Install OS
Right-click VM → Connect
Click Start
VM boots from ISO

### Step 6: Windows Server Installation

Inside VM:

Select:
Language, Time, Keyboard → Next
Click Install Now
Choose Edition:
Standard / Datacenter
Desktop Experience (GUI recommended for beginners)
Accept License
Choose:
Custom: Install Windows only
Select Disk → Click Next

Installation will proceed automatically.














