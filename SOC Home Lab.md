# Setting up a SOC Home Lab Environment 🖥️💻

### Chapter 1: Choosing Your Virtualization Environment
1. Decide where you want to host your virtual machines (VMs). Virtual machines let you run multiple operating systems on a single computer.
 - There are many virtualization platforms available, such as VMware Workstation, Hyper-V, and VirtualBox.

### For this tutorial, we’ll be using VirtualBox because it’s free, widely used, and beginner-friendly.
<img width="800" alt="image" src="https://github.com/user-attachments/assets/28935135-6a96-4731-aef1-6cdcbd268e19" />

2. Once downloaded open the installer from your file explorer.
   
- Follow the setup wizard and install VirtualBox. Launch it—you’ll use this to create and manage your virtual machines.

## Chapter 2: Preparing Your Virtual Machines

1. For this SOC lab, we’ll use two core systems:

-  Windows 10 (for simulating endpoints and practicing detection, and smoother setup)

-  Kali Linux (a penetration testing and security tool powerhouse)

## Chapter 2.1: Downloading and Installing Windows 10
1. Go to the official Windows 10 download page. Download Now.

2. Run the installer and select “Create installation media”.

3. Use the recommended options for your PC, then choose “ISO file”.

4. Once the ISO finishes downloading, open VirtualBox and click “New”.

5. Name your VM, select the folder location, and attach the ISO file.

6. Assign resources based on your computer’s capacity. Recommended minimums:

 - Memory (RAM): 2 GB (2048 MB)

 - Processors: 1 CPU

 - Virtual Hard Disk: 50 GB.

7. Complete the setup and click “Start” to launch your Windows VM.
<img width="500" alt="image" src="https://github.com/user-attachments/assets/4c0765e9-10cf-4705-8caa-0253ed0d7644" />

### 💭When asked for a product key, choose “I don’t have a product key.” You’ll still be able to complete the installation

# Chapter 3: Downloading and Installing Kali Linux
Next, we’ll add Kali Linux to our lab.

1. Go to the Kali Linux download page.

Under Virtual Machines, select the VirtualBox image. (This option makes setup much faster.)

<img width="500" alt="image" src="https://github.com/user-attachments/assets/3eba1a2e-816c-4441-827e-9b178430cf10" />
<br> 
2. Install Kali and extract the compressed folder contents into VirtualBox (7-Zip makes it easy to extract, I recommend it for a quicker install, or install it using the same method as Windows VM)
<br>
<br> 
<img width="650" alt="image" src="https://github.com/user-attachments/assets/d95adbd9-880d-4fd3-9423-b14dee9e0afd" />
 
3. Start the Kali VM & set up a user account

<img width="300" alt="image" src="https://github.com/user-attachments/assets/05950e4e-d181-48e3-be24-7433bf94a101" />

# Chapter 4: Install Splunk Enterprise onto your Windows machine
Step 1: Install Splunk Enterprise; without this, you will not be able to log in through your web browser
<img width="1835" height="328" alt="image" src="https://github.com/user-attachments/assets/69bdef3d-044d-48af-9ddb-07307bb9e00e" />

Step 2: Create an account or login into Splunk and verify email to proceed with download. 
<img width="300" alt="image" src="https://github.com/user-attachments/assets/e1a0a31b-5b6d-4c32-a2ae-068e4025a31c" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/4f55e79b-349b-4568-a0ef-de220a2fce41" />

<br> 

<img width="550" alt="image" src="https://github.com/user-attachments/assets/4908332c-f9ea-4128-a728-c8f7588cdad0" />

‼️I chose Virtual Account as there was no other options (do not pick Domain Account, since Windows 10 VM is standalone and isn't joined to an Active Directory domain)

<img width="400" alt="image" src="https://github.com/user-attachments/assets/9349c901-c155-4048-be14-f11ff223e592" />

Step 3. Create Login (doesn't need to be the same as the one from web)

<img width="300" alt="image" src="https://github.com/user-attachments/assets/fb99711f-6b45-454d-9ea2-a70946e50abe" />

<img width="300" alt="image" src="https://github.com/user-attachments/assets/f9329fa9-99b4-45ee-acc1-f485aafb4e7e" />

# Login and Access 

<img width="320" alt="image" src="https://github.com/user-attachments/assets/7ff021b2-3464-4bd6-a09c-e0e51bdab08d" /> | <img width="320" alt="image" src="https://github.com/user-attachments/assets/4424e2b6-113c-4dc7-b7b5-e70cb2736fe3" /> 





