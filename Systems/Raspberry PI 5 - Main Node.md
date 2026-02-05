# Setup Pi
Before I can begin with any fun things I need to image my pi and set it up for use with Proxmox. I will be installing raspberry pi os lite 64-bit. 
## Image Pi

1. Download Pi Imager from https://www.raspberrypi.com/software/
	 ![[Pasted image 20260204225255.png]]
2. Plug MicroSD card into computer
3. Run the dmg/exe
	1. Select Device: Raspberry PI 5
	2. OS: Raspbery Pi OS Lite 64-bit
	3. Select Micro SD Card
	4. Hostname: galen-node1
	5. Capital City: Washington, D.C
	6. Username: galen
	7. Password: apassword
	8. No WiFi
	9. Enable SSH
		* Use public key authentication
		* Add SSH key - generate ssh key with ssh-keygen if you dont have one
	10. Write
	![[Pasted image 20260204230535.png]]
4. Connect Pi to power and ethernet
## Connect To Pi
Now that we have the pi setup we will use nslookup to find the ip based of our hostname.
