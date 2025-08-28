# VMWare
## VMWare Workstation
Out of the box VMWare workstation will not function if Docker Desktop was previously installed - the two do not function properly together.
These are the services (hyperv, containers, WSL) that need to be on for Docker Desktop and associated kubernetes cluster to come up.

![image](https://github.com/user-attachments/assets/d228a6ba-ec70-44a7-94ad-b87118f67c1b)

If you wish to run VMWare Workstation instead of docker for finer VM level control disable the following services)
- disable hyperv, containers, virtual machine platform - on windows systems to be able to spin up VT-x nested virtualization (docker and kubernetes in the VM) and WSL2
- Solves "VMware Workstation does not support nested virtualization on this host."
- Solves "Virtualized Intel VT-x/EPT is not supported on this platform." - Workstation 16.1.2 

![image](https://github.com/user-attachments/assets/d341c397-1a5c-4c5c-ba9b-dfe05c94a507)
![image](https://github.com/user-attachments/assets/c608a39d-7416-416b-baa3-a60692df161d)

![image](https://github.com/user-attachments/assets/846aba78-111d-406f-91ef-c9d682512673)

## VMWare Fusion
VMWare fusion works very well on OSX
### VMWare Fusion 13.6.3 OSX ARM64
- Download latest ARM64 24.04 ISO https://ubuntu.com/download/server/arm

### Turn on bridge networking mode to enable external IPAM

Either during VM creation or after

During

<img width="633" alt="Screenshot 2024-12-13 at 09 35 03" src="https://github.com/user-attachments/assets/40ae464f-80c0-4b81-85ff-ea24abd5672b" />

<img width="1274" alt="Screenshot 2024-12-13 at 09 36 37" src="https://github.com/user-attachments/assets/3651465f-309e-4237-9f3b-3aaa356b0b88" />

<img width="1271" alt="Screenshot 2024-12-13 at 09 37 50" src="https://github.com/user-attachments/assets/14789bbd-cc26-4802-8406-58e33a193c70" />

After

switch from the private to public network by selecting "Virtual Machine | Network Adapter | Bridged

<img width="754" alt="Screenshot 2024-12-13 at 09 05 29" src="https://github.com/user-attachments/assets/226cbcb8-b0f0-4ef5-9713-06f4d5d649ca" />

or attach to an existing NIC to get an externally accessible IP address

![Screenshot 2025-06-22 at 09 59 01](https://github.com/user-attachments/assets/3c0d1ce2-4cd8-48b2-9632-ad0495bcdd6f)

resulting address

![Screenshot 2025-06-22 at 09 59 15](https://github.com/user-attachments/assets/40a47ffe-b1fb-4ae1-9ff3-1b45ded724d4)

### VMWare Fusion running Windows 11 VMs
- https://knowledge.broadcom.com/external/article?legacyId=95031


# Kubernetes
- https://github.com/ObrienlabsDev/blog/wiki/Kubernetes