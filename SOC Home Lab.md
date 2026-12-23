# Setting up a SOC Home Lab Environment 
<br>

## Chapter 1: Choosing Your Virtualization Environment

1. Decide where you want to host your virtual machines (VMs). Virtual machines let you run multiple operating systems on a single computer.

There are many virtualization platforms available, such as VMware Workstation, Hyper-V, and VirtualBox.

### For this tutorial, we’ll be using VirtualBox because it’s free, widely used, and beginner-friendly.
<img width="1888" height="853" alt="image" src="https://github.com/user-attachments/assets/28935135-6a96-4731-aef1-6cdcbd268e19" />

2. Once downloaded open the installer from your file explorer.
   
Follow the setup wizard and install VirtualBox. Launch it—you’ll use this to create and manage your virtual machines.
<br>
## Chapter 2: Preparing Your Virtual Machines

1. For this SOC lab, we’ll use two core systems:

Windows 10 (for simulating endpoints and practicing detection, and smoother setup)

Kali Linux (a penetration testing and security tool powerhouse)
<br>
## 2.1 Downloading and Installing Windows 10
1. Go to the official Windows 10 download page. Download Now.

2. Run the installer and select “Create installation media”.

3. Use the recommended options for your PC, then choose “ISO file”.

4. Once the ISO finishes downloading, open VirtualBox and click “New”.

5. Name your VM, select the folder location, and attach the ISO file.

6. Assign resources based on your computer’s capacity. Recommended minimums:

Memory (RAM): 2 GB (2048 MB)

Processors: 1 CPU

Virtual Hard Disk: 50 GB.

Complete the setup and click “Start” to launch your Windows VM.
### 💭When asked for a product key, choose “I don’t have a product key.” You’ll still be able to complete the installation
