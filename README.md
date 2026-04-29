# Azure Domain Controller Lab (Windows Server 2022)

## Goal

* Create a Windows Server VM in Azure
* Assign static private IP
* Install AD DS
* Promote to Domain Controller
* Validate Active Directory

---

## Phase 1 — Create Azure Virtual Machine

1. Go to Azure Portal
2. Create a Virtual Machine
3. Configure:

   * Resource Group: **RG-AD-LAB**
   * VM Name: **DC01**
   * OS: **Windows Server 2022**
   * Size: **Standard B2s**

---

## Phase 2 — Configure Static IP

1. Go to VM → Networking
2. Open Network Interface
3. Go to IP Configurations
4. Set:

   * Assignment: **Static**
   * IP: **10.0.0.4**

---

## Phase 3 — Connect to VM

* Use RDP
* Login with:

  ```
  azureadmin
  ```

---

## Phase 4 — Install AD DS

1. Open Server Manager
2. Add Roles and Features
3. Select:

   * Active Directory Domain Services
   * DNS Server

---

## Phase 5 — Promote to Domain Controller

1. Click "Promote this server to a domain controller"

2. Select:

   * New Forest
   * Domain: **corp.local**

3. Configure:

   * DNS 
   * Global Catalog 
   * DSRM Password

---

## Phase 6 — Validation

### Check AD

* Active Directory Users and Computers
* Confirm domain: **corp.local**

### Check DNS

* Forward Lookup Zone
* `_msdcs` record

### Run Health Check

```powershell
dcdiag
```

---

## 📸 Screenshots

See `/screenshots` folder for proof.



<img width="907" height="823" alt="image" src="https://github.com/user-attachments/assets/6a7b89ee-0c0f-49a5-9958-07f521c6b510" />


<img width="939" height="814" alt="image" src="https://github.com/user-attachments/assets/b7873769-7933-43c8-ad54-1d889552be4a" />

<img width="891" height="738" alt="image" src="https://github.com/user-attachments/assets/019d3222-feca-4759-9550-0e0adc936e97" />


<img width="817" height="247" alt="image" src="https://github.com/user-attachments/assets/fea95cad-ba5b-4468-a923-a16e2fa6bb1a" />


<img width="975" height="849" alt="image" src="https://github.com/user-attachments/assets/4a8c361b-aead-48ef-bcd1-b80e7beedc25" />


<img width="975" height="323" alt="image" src="https://github.com/user-attachments/assets/3a289ba9-1534-4205-98cd-36f05c7ff063" />

<img width="975" height="442" alt="image" src="https://github.com/user-attachments/assets/f7a8e97e-4ce0-42f8-a2a4-32aa8d23672e" />


<img width="975" height="451" alt="image" src="https://github.com/user-attachments/assets/00da95f9-06ca-4357-b908-214fb9b241fb" />

<img width="564" height="661" alt="image" src="https://github.com/user-attachments/assets/dc7ae744-d991-4cb0-af3d-50edc58620f7" />


<img width="975" height="472" alt="image" src="https://github.com/user-attachments/assets/2abb5424-d2a6-4b81-b20b-93e3e81c8cea" />


<img width="801" height="298" alt="image" src="https://github.com/user-attachments/assets/82a33f83-6929-42f7-bea4-ed4c949eab2b" />




<img width="792" height="532" alt="image" src="https://github.com/user-attachments/assets/83dcacbb-ffcf-40fa-ac8e-9167c8b321b7" />


<img width="975" height="574" alt="image" src="https://github.com/user-attachments/assets/c4c11f3f-4770-439a-809b-e9b79f03d4bd" />



<img width="641" height="669" alt="image" src="https://github.com/user-attachments/assets/25bd8b51-9c6a-48b3-bf7c-3359d875c5db" />





<img width="975" height="596" alt="image" src="https://github.com/user-attachments/assets/a945fe39-45ab-4fdb-a196-d194b5bdb2ef" />



<img width="1138" height="648" alt="image" src="https://github.com/user-attachments/assets/0dd86889-fd55-40ce-933e-f2ec4ed0d435" />


<img width="975" height="702" alt="image" src="https://github.com/user-attachments/assets/6e642bdd-3fa8-4770-98f9-3481ec8e5c2e" />



Phase 5 Promote to Domain Controler



<img width="712" height="701" alt="image" src="https://github.com/user-attachments/assets/fd1a0f5a-c900-4df5-88a5-10b901af1225" />

<img width="975" height="705" alt="image" src="https://github.com/user-attachments/assets/c91b2ff4-6cb5-479d-a818-d72293d8fad1" />

<img width="975" height="709" alt="image" src="https://github.com/user-attachments/assets/5f807992-37d1-4fcf-9f82-6b4ff65f4629" />

<img width="975" height="720" alt="image" src="https://github.com/user-attachments/assets/09e538dc-04cd-4fce-923a-e584e1f7b3ec" />

<img width="975" height="738" alt="image" src="https://github.com/user-attachments/assets/107e41d9-69cc-4762-89da-e944168c1450" />

<img width="975" height="726" alt="image" src="https://github.com/user-attachments/assets/d330ff26-3a67-45b8-be99-c9c0e86b5f56" />


<img width="975" height="705" alt="image" src="https://github.com/user-attachments/assets/72fdff0e-2648-47f1-9f81-ee342c8e3af4" />



<img width="975" height="640" alt="image" src="https://github.com/user-attachments/assets/27d7e91d-940c-486e-b131-f4fd81e12ef9" />


<img width="975" height="987" alt="image" src="https://github.com/user-attachments/assets/505036d1-09f2-4a5a-b904-0ebd85492e22" />

<img width="975" height="634" alt="image" src="https://github.com/user-attachments/assets/72289098-99cd-4f0c-a406-f6740eb99c40" />





<img width="1334" height="383" alt="image" src="https://github.com/user-attachments/assets/6f8fcc2f-ba75-4925-a694-411feb1d3e7a" />


<img width="1341" height="969" alt="image" src="https://github.com/user-attachments/assets/b2fe96be-316d-4e52-8ccd-4ce3d81fac5b" />

---

## Skills Demonstrated

* Azure Infrastructure
* Active Directory (AD DS)
* DNS Configuration
* Identity & Access Management (IAM)

---

## Key Takeaways

* Static IP is mandatory for Domain Controllers
* DNS is critical for AD functionality
* Azure supports hybrid identity environments

---


---


Bebeto N.
