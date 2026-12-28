Network Configuration and Troubleshooting in Virtual Machines (VMs)
1. Introduction
Network configuration in a virtual machine refers to setting up network connectivity so that a VM can communicate with the host computer, other virtual machines, and external networks such as the internet.

Network troubleshooting involves identifying and resolving problems that prevent a VM from connecting to a network.
2. Types of Network Configurations in VirtualBox
1. NAT (Network Address Translation)
- Allows a VM to access the internet using the host computer's network connection.
- The VM uses a private IP address.
- Other computers generally cannot directly initiate connections to the VM.
- Port forwarding can be used for incoming SSH connections.
2. Bridged Adapter
- Connects the VM directly to the physical network.
- The VM receives an IP address from the network's DHCP server.
- The VM can communicate with other devices on the same network.
- Useful for remote access using SSH.
3. Host-Only Adapter
- Creates a private network between the host computer and virtual machines.
- Allows communication between the host and VM.
- Does not normally provide internet access by itself.
4. Internal Network
- Allows communication between virtual machines connected to the same internal network.
- VMs cannot directly communicate with the host computer.
- Commonly used for isolated testing environments.
3. Steps for Network Configuration in a VM
1. Shut down the virtual machine.
2. Open VirtualBox.
3. Select the required VM.
4. Open Settings.
5. Navigate to Network.
6. Enable the network adapter.
7. Select the required network mode (NAT, Bridged, Host-only or Internal Network).
8. Click OK and start the VM.
9. Open the Ubuntu terminal.
10. Check the network interface and IP address.
Command:
ip a


4. Checking Network Connectivity
After configuring the network, test whether the VM can communicate with other devices.

Ping Command:
ping 192.168.1.10


The ping command sends packets to another IP address to check whether the destination is reachable.
- Reply from: The destination is responding.
- Request timed out: No response was received.
- Destination host unreachable: The network cannot find a path to the destination.
Stop continuous ping using Ctrl + C.
5. Checking Network Interface
Use the following command:
ip link


It displays all available network interfaces and their status.
- UP: Network interface is enabled.
- DOWN: Network interface is disabled.

![alt text](image-4.png)
![alt text](image-3.png)