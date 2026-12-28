1. Download and Install Oracle VirtualBox
Oracle VirtualBox is a free virtualization software that allows users to run multiple operating systems on a single physical computer.

Steps:
1. Visit the official website: https://www.virtualbox.org/wiki/Downloads
2. Download the Windows hosts installer.
3. Open the downloaded installation file.
4. Click Next and follow the installation instructions.
5. Accept the default settings.
6. Click Install and wait for installation to complete.
7. Click Finish to launch VirtualBox.
2. Download Ubuntu ISO File
An ISO file is a disk image containing all the necessary files required to install an operating system.

Steps:
1. Visit https://ubuntu.com/download/desktop
2. Download the latest Ubuntu LTS version.
3. Save the ISO file on your computer.
4. Wait for the download to complete.
3. Create a New Virtual Machine in VirtualBox
Steps:
1. Open Oracle VirtualBox.
2. Click on the New button.
3. Enter the virtual machine name as Ubuntu.
4. Select Type as Linux.
5. Select Version as Ubuntu (64-bit).
6. Browse and select the downloaded Ubuntu ISO file.
7. Allocate RAM (4 GB recommended).
8. Assign 2 CPU processors.
9. Create a virtual hard disk of 25–30 GB.
10. Select VDI (VirtualBox Disk Image).
11. Select Dynamically Allocated storage.
12. Click Finish to create the virtual machine.
4. Install Ubuntu Operating System
Steps:
1. Select the Ubuntu VM and click Start.
2. Wait for the Ubuntu installation screen.
3. Select the preferred language.
4. Click Install Ubuntu.
5. Select the keyboard layout.
6. Choose Interactive Installation.
7. Select the default application installation.
8. Configure updates and third-party software options.
9. Select Erase disk and install Ubuntu.
   - This only affects the virtual hard disk, not your laptop's actual hard drive.
10. Confirm the installation settings.
11. Create a user account by entering:
    - Name
    - Computer name
    - Username
    - Password
12. Select your geographical location and timezone.
13. Click Install and wait for the installation to complete.
14. Restart the virtual machine.
15. Log in using your created username and password.
Result: Ubuntu is successfully installed in VirtualBox.
5. Login to Ubuntu and Check Its IP Address
After installing Ubuntu, open the terminal using Ctrl + Alt + T.

Execute the following command:
ip a
Explanation:

The ip a command displays all network interfaces and their assigned IP addresses.

Example output:
1: lo:
    inet 127.0.0.1/8

2: enp0s3:
    inet 10.0.2.15/24
- lo: Loopback network interface.
- enp0s3: Virtual machine network interface.
- 10.0.2.15: Example IP address of the Ubuntu VM.
6. Install and Configure SSH on Ubuntu
SSH (Secure Shell) is a network protocol used to securely access and manage another computer remotely over a network.

Steps:
1. Open the Ubuntu terminal.
2. Update the package list:
sudo apt update
3. Install the SSH server:
sudo apt install openssh-server -y
4. Start the SSH service:
sudo systemctl start ssh
5. Enable SSH automatically at system startup:
sudo systemctl enable ssh
6. Check the SSH service status:
sudo systemctl status ssh
7. If UFW firewall is enabled, allow SSH connections:
sudo ufw allow ssh
Result: SSH server is successfully installed and configured on Ubuntu.
7. Configure VirtualBox Network for SSH
To connect to an Ubuntu VM using the default NAT network, configure port forwarding.

Steps:
1. Shut down the Ubuntu virtual machine.
2. Open VirtualBox.
3. Select Ubuntu VM and click Settings.
4. Navigate to Network.
5. Keep Adapter 1 set to NAT.
6. Open Advanced and select Port Forwarding.
7. Add the following configuration:
Setting	Value
Name	SSH
Protocol	TCP
Host IP	127.0.0.1
Host Port	2222
Guest IP	Leave blank
Guest Port	22
8. Save the settings.
9. Start the Ubuntu VM.
8. Connect to Ubuntu VM from Laptop Using SSH
After configuring SSH and port forwarding, connect to Ubuntu from Windows.

Steps:
1. Open Command Prompt or PowerShell on your laptop.
2. Execute the following command:
ssh -p 2222 ubuntu@127.0.0.1
3. Replace ubuntu with your actual Ubuntu username.
4. Type yes if asked to confirm the host authenticity.
5. Enter your Ubuntu password.
6. After successful authentication, you will get access to the Ubuntu terminal remotely.
Result: Ubuntu VM is successfully accessed from your laptop using SSH.
9. Verify SSH Connection
Execute the following commands after connecting:
Command	Description
whoami                  	Displays the current username.
hostname                	Displays the computer name.
ip a	                    Displays IP addresses.
lsb_release -a	            Displays Ubuntu version information.
sudo systemctl status ssh	Checks SSH service status.
exit	                    Terminates the SSH connection.
