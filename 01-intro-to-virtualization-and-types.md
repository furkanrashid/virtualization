Virtualization and Its Types – Structured Notes
1. What is Virtualization?
Virtualization is a technology that allows us to create virtual versions of physical computer resources, such as operating systems, servers, storage devices and networks.

It allows a single physical computer to run multiple virtual machines (VMs), each having its own operating system and applications.

Example: A Windows computer can run Linux inside a virtual machine without replacing the original Windows operating system.
Main Features of Virtualization
1. Allows multiple operating systems to run on one physical machine.
2. Improves hardware utilization.
3. Reduces hardware and maintenance costs.
4. Provides isolation between virtual machines.
5. Makes backup and recovery easier.
6. Allows flexible allocation of resources.
2. How Does Virtualization Work?
Virtualization works with the help of a software layer called a Hypervisor.

A hypervisor creates and manages virtual machines by distributing the physical computer's resources, such as:
- CPU
- RAM
- Storage
- Network resources
Each virtual machine behaves like an independent computer and can run its own operating system.
3. What is a Virtual Machine (VM)?
A Virtual Machine (VM) is a software-based computer that works like a physical computer.

It has virtual hardware, an operating system and applications.

Example: Running Ubuntu Linux inside a Windows computer using VMware or VirtualBox.
4. What is a Hypervisor?
A Hypervisor, also known as a Virtual Machine Monitor (VMM), is software or firmware that creates, manages and runs virtual machines.

It allocates physical hardware resources to different virtual machines.
Types of Hypervisors
There are two main types of hypervisors.

1. Type 1 Hypervisor (Bare-Metal Hypervisor)
- Runs directly on the physical hardware.
- Does not require a host operating system.
- Provides better performance and efficiency.
- Commonly used in data centres and enterprise servers.
Examples:
- VMware ESXi
- Microsoft Hyper-V (bare-metal deployment)
- Xen
2. Type 2 Hypervisor (Hosted Hypervisor)
- Runs on top of an existing operating system.
- Works like a normal application.
- Easy to install and use.
- Commonly used for learning, testing and personal purposes.
Examples:
- Oracle VirtualBox
- VMware Workstation
- VMware Fusion
Difference Between Type 1 and Type 2 Hypervisors
Type 1 Hypervisor	Type 2 Hypervisor
Runs directly on hardware.	Runs on a host OS.
Better performance.	Additional overhead.
Mainly used in servers.	Mainly used on personal computers.
More efficient for large-scale virtualization.	Easier for beginners.
Example: VMware ESXi.	Example: VirtualBox.
5. Types of Virtualization
Virtualization is divided into several types depending on the computer resources being virtualized.
1. Server Virtualization
Server virtualization divides one physical server into multiple virtual servers.

Each virtual server can run its own operating system and applications independently.

Example: A company uses one physical server to run multiple virtual servers for different departments.

Advantages:
- Reduces hardware costs.
- Improves resource utilization.
- Simplifies server management.
- Provides better flexibility.
2. Desktop Virtualization
Desktop virtualization allows users to access a desktop environment hosted on a remote server instead of depending entirely on a local computer.

Users can access their desktop from different devices through a network.

Example: Employees accessing their office desktops remotely from home.

Advantages:
- Remote desktop access.
- Centralized management.
- Improved data security.
- Easy maintenance.
3. Operating System Virtualization
Operating system virtualization allows multiple isolated environments to run on the same operating system kernel.

These environments are commonly called containers.

Unlike traditional virtual machines, containers generally share the host operating system kernel.

Example:
- Docker
- LXC
Advantages:
- Lightweight.
- Fast startup.
- Efficient resource utilization.
- Easy application deployment.
4. Storage Virtualization
Storage virtualization combines multiple physical storage devices into a single logical storage system.

Users can access storage without needing to know the exact physical location of the data.

Example: Combining multiple hard drives or storage devices into one centrally managed storage pool.

Advantages:
- Simplifies storage management.
- Improves storage utilization.
- Makes data management easier.
- Supports backup and recovery.
5. Network Virtualization
Network virtualization combines or divides physical network resources to create virtual networks.

It allows administrators to manage network resources independently of the physical hardware.

Example:
- Virtual LAN (VLAN).
- Software-Defined Networking (SDN).
- Virtual private networks (VPNs).
Advantages:
- Better network management.
- Improved flexibility.
- Network isolation.
- Easier resource allocation.
6. Application Virtualization
Application virtualization allows applications to run in an isolated environment without requiring traditional installation directly into the host operating system.

Example: Microsoft App-V.

Advantages:
- Reduces software compatibility problems.
- Simplifies application deployment.
- Provides application isolation.
- Makes application management easier.
7. Data Virtualization
Data virtualization allows users to access data from different sources through a single logical view without physically moving or copying all the data into one location.

Example: Accessing information from multiple databases through one unified interface.

Advantages:
- Provides centralized data access.
- Reduces data duplication.
- Simplifies data integration.
- Improves data accessibility.
6. Advantages of Virtualization
1. Cost Reduction: Reduces the need to purchase multiple physical computers and servers.
2. Better Resource Utilization: Makes efficient use of CPU, RAM and storage.
3. Flexibility: Allows multiple operating systems to run on one machine.
4. Isolation: Problems in one virtual machine generally do not affect other virtual machines.
5. Easy Backup: Virtual machines can be backed up and restored.
6. Scalability: Resources can be allocated according to requirements.
7. Testing Environment: Developers can test software and operating systems safely.
7. Disadvantages of Virtualization
1. Performance Overhead: Virtual machines may perform slower than physical machines.
2. Resource Consumption: Multiple virtual machines require significant RAM, CPU and storage.
3. Management Complexity: Managing multiple virtual machines can be complicated.
4. Security Risks: A hypervisor vulnerability can potentially affect multiple virtual machines.
5. Initial Setup Cost: Enterprise virtualization infrastructure can be expensive.
8. Virtualization vs Cloud Computing
