Creating a Virtual Machine (VM) on VMware ESXi
1. Introduction
VMware ESXi is a Type-1 (bare-metal) hypervisor that runs directly on physical hardware. It allows users to create and manage multiple virtual machines (VMs) on a single physical server.

A Virtual Machine is a software-based computer that behaves like a physical computer. It has virtual CPU, RAM, storage, network adapters and an operating system.
2. Requirements for Creating a VM
Before creating a virtual machine on VMware ESXi, the following requirements should be available:
1. Physical Server: A computer or server with compatible hardware.
2. VMware ESXi: ESXi hypervisor installed on the physical server.
3. Web Browser: To access the ESXi Host Client.
4. ISO File: Operating system installation file, such as Windows or Linux.
5. Storage: Available datastore space for the virtual machine.
6. Network: A configured virtual switch and network connection.


3. Steps to Create a Virtual Machine on VMware ESXi
Step 1: Access VMware ESXi
1. Open a web browser on your computer.
2. Enter the IP address of your ESXi server.
3. The address generally follows this format:
https://ESXi-IP-Address/ui
4. Enter your username and password.
5. Log in to the VMware ESXi Host Client.
Step 2: Create a New Virtual Machine
1. After logging in, open the ESXi dashboard.
2. Navigate to Virtual Machines.
3. Click on Create / Register VM.
4. Select the option Create a new virtual machine.
5. Click Next.
Step 3: Select the VM Name and Operating System
Enter the basic details of your virtual machine:
- Name: Give your VM a suitable name, such as Windows-Server.
- Compatibility: Select the appropriate ESXi compatibility version.
- Guest OS Family: Choose Windows or Linux.
- Guest OS Version: Select the specific operating system version.
Click Next.
Step 4: Select Storage (Datastore)
1. Select the datastore where the VM files will be stored.
2. Check the available storage capacity.
3. Select a datastore with sufficient free space.
4. Click Next.
Note: A datastore is a storage location used by ESXi to store virtual machine files, virtual disks and configuration files.
Step 5: Customize Virtual Machine Hardware
In this step, allocate hardware resources to the virtual machine.
Hardware	Description
CPU	Number of virtual processors
Memory (RAM)	Amount of RAM allocated
Hard Disk	Storage capacity of the VM
Network Adapter	Connects the VM to a virtual network
CD/DVD Drive	Used to mount the operating system ISO file
USB Controller	Allows USB device connectivity when supported
For example, a basic VM configuration:
- CPU: 2 vCPUs
- RAM: 4 GB
- Hard Disk: 50 GB
- Network Adapter: VM Network
- CD/DVD Drive: Operating System ISO
Step 6: Attach the ISO File
1. Find the CD/DVD Drive section.
2. Select Datastore ISO File.
3. Browse the datastore and select the required ISO file.
4. Enable Connect at power on.
5. Click Next.
Note: An ISO file contains the installation files of an operating system.
Step 7: Review and Finish
1. Review all the virtual machine settings.
2. Verify CPU, RAM, storage and network configuration.
3. Check the selected operating system.
4. Click Finish.
Your virtual machine will now be created and will appear in the Virtual Machines list.
Step 8: Power On the Virtual Machine
1. Select the newly created virtual machine.
2. Click Power On.
3. Open the VM console.
4. The operating system installation process will start from the attached ISO file.
5. Follow the operating system installation instructions.
![alt text](image.png)