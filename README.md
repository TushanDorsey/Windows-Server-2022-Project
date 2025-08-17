# IE200 Capstone Project

## Project Overview
This project simulates a functional enterprise network for **Advanced Financial Asset Inclusion Knowledge (AFAIK)** with two locations:

- **Deadhorse, PA (Headquarters)**  
  - Domain Controller (AD DS)  
  - DNS Server  
  - DHCP Server  
  - File Services & Resource Manager  

- **Bargaintown, NJ (Branch)**  
  - Domain Controller (Additional DC)  
  - WSUS Server  
  - Backup Server  

All servers and workstations are implemented as **Windows Server 2022 Standard (Desktop Experience) virtual machines** using internal network adapters.  

---

## Domain Controller / DNS / AD Configuration

### Objective
Deploy and configure a two-server Windows Server environment:
- Promote one server to a Domain Controller.
- Configure the other as a DNS server.
- Join the DNS server to the newly created Active Directory domain.  

This hands-on lab builds skills in **domain management, networking, and Windows Server administration**.

### Skills Learned
- Deploying and configuring Windows Server virtual machines.  
- Promoting a Windows Server to an Active Directory Domain Controller.  
- Installing and configuring DNS server roles.  
- Assigning static IPs and managing server networking.  
- Joining servers to an Active Directory domain.  
- Verifying domain membership and DNS replication.  
- Troubleshooting domain and DNS connectivity issues.  

### Tools Used
- VirtualBox or VMware Workstation for VM deployment  
- Windows Server 2022 Standard (Desktop Experience)  
- Server Manager for adding roles and features  
- Active Directory Domain Services (AD DS)  
- DNS Manager for DNS configuration  
- Command-line tools (e.g., `nslookup`, `ping`)  

---

## Setup Steps

1. **Install Windows Server 2022** on two virtual machines and assign static IPs.
   - Example IPs:
     - Deadhorse DC: `172.25.11.1`
   ![Step 1 Screenshot] <img width="1013" height="832" alt="image" src="https://github.com/user-attachments/assets/cef1bb29-4e58-4ebf-b630-969d320b8e4c" />



     - Bargaintown Branch DC: `172.25.11.2`  
   ![Step 1 Screenshot] 

2. **Rename servers** with meaningful hostnames (e.g., `DEADHORSE-DC`, `BARGAINTOWN-DC`).  
   ![Step 2 Screenshot] <img width="1013" height="832" alt="image" src="https://github.com/user-attachments/assets/353313f8-9bd2-4e28-9330-2c0162ddbf34" />

   <img width="1007" height="835" alt="image" src="https://github.com/user-attachments/assets/ce897d52-c8ab-4a37-83e3-babf48c2bec1" />


4. **Promote `DEADHORSE-DC` to Domain Controller** with a new forest/domain (`afaik.local`).  
   ![Step 3 Screenshot]<img width="1001" height="775" alt="image" src="https://github.com/user-attachments/assets/275a375a-7937-4539-b0bc-7057478c6522" />


5. **Install DNS Server role** on `BARGAINTOWN-DC`.  
   ![Step 4 Screenshot]<img width="1003" height="777" alt="image" src="https://github.com/user-attachments/assets/5e9d6f30-c804-476b-9113-20a1477f9ce0" />


6. **Configure DNS** on branch server to point to HQ DC.  
   ![Step 5 Screenshot]<img width="980" height="769" alt="image" src="https://github.com/user-attachments/assets/eac3a00e-3e1a-4159-86bf-341e6bb200d4" /> <img width="997" height="771" alt="image" src="https://github.com/user-attachments/assets/fabe746d-2725-4193-8a2e-204ad4b3503b" />



7. **Join branch server to domain** using domain admin credentials.  
   ![Step 6 Screenshot]<img width="523" height="587" alt="image" src="https://github.com/user-attachments/assets/991063e4-3856-408c-90fc-48f767bed8ee" />



8. **Restart branch server** and confirm domain membership.  
   ![Step 7 Screenshot]<img width="984" height="772" alt="image" src="https://github.com/user-attachments/assets/eb144c5c-5da4-423d-9e9c-75a8e55bac3d" />

9. **Verify DNS replication and domain connectivity** using DNS Manager and networking tools (`nslookup`, `ping`).  
   ![Step 8 Screenshot]<img width="996" height="778" alt="image" src="https://github.com/user-attachments/assets/a2d41360-e792-4038-8e33-b5c03b066bef" />


---

## Additional Configurations

### DHCP (Deadhorse)
- Scope: `172.25.11.1 – 172.25.11.20`  
- Exclusions: `172.25.11.1 – 172.25.11.5`  
- Router: `172.25.11.20`  
- DNS: `172.25.11.1`  
<img width="903" height="795" alt="image" src="https://github.com/user-attachments/assets/4f461a81-eda2-4601-9b2a-8a09fda7f6be" />

### File Server Resource Manager (Deadhorse)
- Folder: `C:\Public Files`  
- File screening: block pictures, audio, video, compressed files  
<img width="940" height="801" alt="image" src="https://github.com/user-attachments/assets/0241ac51-b544-4c2f-9d4d-45a6f22e2b9e" />

### WSUS & Backup (Bargaintown)
- WSUS Products: Exchange 2003, SQL Server  
- Classifications: Definition Updates, Service Packs, Driver Sets, Tools  
- Backup: `C:\BT Backup` scheduled 8:00 AM & 7:00 PM daily  

---

## Active Directory Structure

### Organizational Units
- Finances  
- HumanResources  
- Production  

### Groups
| OU | Group Name |
|----|------------|
| Finances | AFAIK_FIN |
| HumanResources | AFAIK_HR |
| Production | AFAIK_PROD |
<img width="775" height="545" alt="image" src="https://github.com/user-attachments/assets/86e0a02b-a802-4253-8283-7ce1e24f0659" />

### Users
| OU | Usernames | Password |
|----|----------|---------|
| Finances | troy.lapposte, randal.curtis, will.olson | P@ssw0rd |
| HumanResources | jody.bartlett, doug.taylor, gaston.garner | P@ssw0rd |
| Production | debra.scelfo, kenya.bautista, lavonne.clarke | P@ssw0rd |
<img width="975" height="754" alt="image" src="https://github.com/user-attachments/assets/2a67d657-56f3-412e-b57e-894d9087d791" />

---

## Group Policy Settings

### Password Policy
- Remember last 5 passwords  
- Minimum password age: 4 days  
- Maximum password age: 75 days  
- Complexity requirements: Enabled  
<img width="781" height="442" alt="image" src="https://github.com/user-attachments/assets/a5f32aad-f4c0-4fda-add6-202b3e050af6" />

### Account Lockout Policy
- Lock accounts after 5 failed attempts  
- Lockout duration: 0 minutes (manual unlock)  
<img width="783" height="556" alt="image" src="https://github.com/user-attachments/assets/76716801-c7b0-44ed-aa32-192711e7a6b9" />

### Auditing
- Account Logon Events: Success & Failure  
- Privilege Use: Success & Failure  
<img width="782" height="587" alt="image" src="https://github.com/user-attachments/assets/9edbb15e-fd38-4640-ab78-40c57f133a76" />

### Security Options
- Rename Administrator → `Chales Xavier`  
- Rename Guest → `Scott Summers`  
<img width="844" height="578" alt="image" src="https://github.com/user-attachments/assets/0ea12930-ed08-4afd-b48b-2db1d8ac3f40" />

---

## Testing & Verification
- Ping between HQ and Branch servers
- <img width="589" height="290" alt="image" src="https://github.com/user-attachments/assets/e956579f-660f-42bf-a294-70c8b77793bc" />
  
- Test domain join and login for created users
- <img width="808" height="820" alt="image" src="https://github.com/user-attachments/assets/daf16d44-a860-47b0-9da0-51b8f081c33e" />

   

---

---

## Author
**Tushan Dorsey**  
IE200 – PC AGE Career Institute Capstone Project 
