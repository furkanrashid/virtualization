Steps to Configure SSH on an Ubuntu Virtual Machine

SSH (Secure Shell) is a network protocol used to securely connect to and manage a remote computer over a network.
Step 1: Update Package Lists

Open the Ubuntu terminal and execute:

sudo apt update

Updates the package information.
Step 2: Install OpenSSH Server

sudo apt install openssh-server -y

Installs the SSH server on the Ubuntu VM.
Step 3: Start SSH Service

sudo systemctl start ssh

Starts the SSH service.
Step 4: Enable SSH Service

sudo systemctl enable ssh

Enables SSH to start automatically whenever Ubuntu boots.
Step 5: Check SSH Service Status

sudo systemctl status ssh

Checks whether the SSH service is running.

Expected status:
Active: active (running)
Step 6: Configure Firewall

If UFW firewall is enabled, allow SSH connections:

sudo ufw allow ssh

Check firewall status:

sudo ufw status

Step 7: Check VM IP Address

ip a

Displays the IP address assigned to the virtual machine.
Step 8: Connect to VM Using SSH

From another computer, open the terminal and execute:

ssh username@IP_address

Example:

ssh ubuntu@192.168.1.10




Command	Purpose
sudo apt update                          	Updates package lists
sudo apt install openssh-server -y      	Installs SSH server
sudo systemctl start ssh	                Starts SSH service
sudo systemctl stop ssh                 	Stops SSH service
sudo systemctl restart ssh	                Restarts SSH service
sudo systemctl enable ssh                  	Enables SSH at startup
sudo systemctl status ssh	                Checks SSH status
sudo ufw allow ssh	                        Allows SSH through firewall
ip a	                                    Displays IP address
ssh username@IP_address	                    Connects to remote VM
exit	                                    Disconnects SSH session

![alt text](image-3.png)