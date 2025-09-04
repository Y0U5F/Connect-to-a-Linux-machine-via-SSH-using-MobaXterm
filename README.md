# How to Connect to a Linux VM via SSH Using MobaXterm

Many developers and engineers work with **Linux** daily.  
Some use it as their **main OS** (great choice!), but others prefer to stick with **Windows**.  
Some even use **Dual Boot**, constantly switching between Windows and Linux, which is tiring and not very efficient.  

The most common solution is running **Linux** on a **Virtual Machine (VM)**.  
While this works, it has its downsides:
- VMs take a long time to boot up.
- They can **lag** or **freeze**, taking your focus away from your work.
- Copying, pasting, and sharing files between Windows and Linux can be annoying.

---

## Table of Contents
1. [Why SSH + MobaXterm?](#why-ssh--mobaxterm)
2. [Prerequisites](#prerequisites)
3. [Steps to Connect via SSH](#steps-to-connect-via-ssh)
   - [1. Start Your Linux VM](#1-start-your-linux-vm)
   - [2. Find the IP Address of Your Linux Machine](#2-find-the-ip-address-of-your-linux-machine)
   - [3. Open MobaXterm](#3-open-mobaxterm)
   - [4. Create a New SSH Session](#4-create-a-new-ssh-session)
   - [5. Enter Connection Details](#5-enter-connection-details)
   - [6. Connect and Authenticate](#6-connect-and-authenticate)
   - [7. Access Your Linux Terminal](#7-access-your-linux-terminal)
4. [Conclusion](#conclusion)
5. [Hashtags](#hashtags)

---

## Why SSH + MobaXterm?

A simpler way to work with Linux is by connecting to your VM via **SSH**.  
With SSH, you can:
- Run your VM in **Headless Mode** (background), reducing resource usage.
- Seamlessly access your Linux terminal from Windows.
- Benefit from MobaXterm’s rich features (multiple sessions, tabbed terminal, file browser, etc.).

---

## Prerequisites
- A **Linux VM** running SSH server.
- **MobaXterm** installed on your Windows machine.  
  [Download here](https://mobaxterm.mobatek.net/download.html).
- Basic knowledge of your Linux **username** and **IP address**.

---

## Steps to Connect via SSH

### 1. Start Your Linux VM
Boot your Linux VM in **Headless Mode** to save system resources.
<img width="570" height="202" alt="3" src="https://github.com/user-attachments/assets/8be691a0-6309-4167-b532-05dd84678aea" />

---

### 2. Find the IP Address of Your Linux Machine
In your Linux terminal, run:
```bash
ifconfig -a
```
<img width="1440" height="710" alt="ifconfig-command" src="https://github.com/user-attachments/assets/414d8608-8d4f-47e3-beaa-73ebbf36b1ed" />


# SSH Connection Guide with MobaXterm

## Steps
<img width="1161" height="698" alt="4" src="https://github.com/user-attachments/assets/f5987c5b-a861-4a49-aa17-0b908e9f6d30" />

Copy the displayed IP address.

### 3. Open MobaXterm
Launch MobaXterm on your Windows system.

### 4. Create a New SSH Session
Click Session (top-left corner).  
Select SSH.

### 5. Enter Connection Details
Remote host: Paste your Linux machine’s IP address.  
Specify username: Enter your Linux username.  
Port: Leave it as 22 (default) unless you configured SSH to use a different port.

### 6. Connect and Authenticate
Click OK to start the session.  
Enter your Linux user’s password when prompted.

### 7. Access Your Linux Terminal
Once authenticated, a new tab will open in MobaXterm, giving you full access to your Linux terminal.  
You can now run commands and interact with your Linux system directly.

---

## Conclusion
Using SSH with MobaXterm gives you a smoother, faster experience when working with Linux.  
No more slow VMs or complicated file transfers — just a powerful, tabbed terminal to get work done efficiently.

---

## Hashtags
#How_to_Linux  
#How_to_MobaXterm  
#How_to_SSH  
