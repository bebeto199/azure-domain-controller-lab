# azure-domain-controller-lab
Deploying Active Directory Domain Controller in Azure (Step-by-Step Lab)
Azure Domain Controller Lab (Windows Server 2022)

##  Overview

This project demonstrates how to deploy an Active Directory Domain Controller in Microsoft Azure using a Windows Server 2022 virtual machine.

## Skills Demonstrated

* Active Directory Domain Services (AD DS)
* Azure Virtual Machines
* DNS Configuration
* Identity & Access Management (IAM)

## Lab Architecture

* Azure VM (DC01)
* Static Private IP
* AD DS + DNS Installed
* Domain: corp.local

## Step-by-Step Implementation

### 1. Create Azure VM

* Windows Server 2022
* Resource Group: RG-AD-LAB
<img width="907" height="823" alt="image" src="https://github.com/user-attachments/assets/e7c3b9ae-46e3-4c35-b273-777a9dd50114" />

* Subscription: Current subscription
* Resource Group: Created a New SG called  RG-AD-LAB
* Virtual machine name: DC01
* Region: choose closest (ex: East US)
* Image: Windows Server 2022 Datacenter
* Size: Standard B2s (good for lab)
* Username: azureadmin
* Password: strong password

### 2. Configure Static IP

* Changed NIC to static private IP

<img width="975" height="451" alt="image" src="https://github.com/user-attachments/assets/60e9212d-e86f-4754-9afc-97899a3535b0" />

<img width="564" height="661" alt="image" src="https://github.com/user-attachments/assets/9f5095fb-dd26-4605-a56e-1e14734fe013" />

<img width="975" height="472" alt="image" src="https://github.com/user-attachments/assets/27ff7e58-bbd3-45c8-962e-47a050540808" />


### 3. Install AD DS Role

* Added Active Directory Domain Services
* Installed DNS Server

### 4. Promote to Domain Controller

* Created new forest: corp.local
* Configured DSRM password

### 5. Validation

* Verified DNS zones
* Ran dcdiag

## Screenshots

See `/screenshots` folder for proof of deployment.

## Key Takeaways

* Static IP is critical for Domain Controllers
* DNS is tightly integrated with Active Directory
* Azure supports hybrid identity setups

## 📎 Future Improvements

* Add second Domain Controller (HA)
* Integrate with Azure AD Connect
* Implement Group Policy Objects (GPOs)

## 👤 Author

Bebeto N.
