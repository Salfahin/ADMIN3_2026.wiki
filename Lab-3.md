## 1.Prerequisite

Delete the ZFS storage by deleting first in datacenter > Storage, then on both hypervisors in disks > ZFS. Check that it disapeared on both Hypervisor level and datacenter level.

Then create a "Directory" type storage on both hypervisors in disks > directory. Give them the same name and same characteristics. Check the "Add to Storage" box so it creates the same link at datacenter level. Now check in datacenter > Storage that you got one entry with the same path both of your hypervisors have.

<img width="1352" height="607" alt="image" src="https://github.com/user-attachments/assets/2c472eb1-466b-47d3-82af-f7d81c7a3928" />

<img width="2432" height="662" alt="image" src="https://github.com/user-attachments/assets/0efbbf16-1cf8-4939-bf75-8099bf6e6cf8" />


## 2.Windows Installation

Download both iso from the following urls : 

UPDATE windows server 2025 eval (mauvaise version sur le screenshot) : https://go.microsoft.com/fwlink/?linkid=2345730&clcid=0x40c&culture=fr-fr&country=fr

Driver iso : https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso

<img width="747" height="361" alt="image" src="https://github.com/user-attachments/assets/a9ad02c0-15d0-40d9-93d5-bd3d021086b4" />

<img width="1682" height="672" alt="image" src="https://github.com/user-attachments/assets/b79b9aed-711f-4b8b-8b8b-3e29cdd968bb" />

<img width="1030" height="402" alt="image" src="https://github.com/user-attachments/assets/655cf5c8-978b-405d-aaca-86cb3d22307c" />

Deploy 2 VM's : One as a Server (will be the DC) , one as a client

<img width="892" height="670" alt="image" src="https://github.com/user-attachments/assets/b5ee4a9c-ecaf-4a1f-9dfb-3e0bca792729" />

<img width="886" height="665" alt="image" src="https://github.com/user-attachments/assets/f84a8ba6-3748-458c-bb4c-70ac23edd582" />

<img width="896" height="675" alt="image" src="https://github.com/user-attachments/assets/6305970d-e680-4895-95af-2f9f119249e2" />


During the install of windows, i had to get drivers from the folder mounted with the VM.
I had to do it a second time to get drivers for the ethernet card so i could use windows update

## 3.Domain configuration

Configuring the name of the server (WINLAB-DC01)

COnfiguring the timezone ( Brussels )

Configuring roles and features : Active Directory Domain Service, DNS, DHCP, File Sharing

Windows Updates (critical)

Restart global

Promoted the server to DC : name of the forest stroll.lab, fixed ipv4 : 10.18.0.5/24 



## 4.Managing AD with ADUC Console

<img width="1016" height="537" alt="image" src="https://github.com/user-attachments/assets/bc9356e5-5efd-4978-84b7-27b4bfed24ef" />

In the users and computers console, create 3 new OU's that will serve as our organizational structure

Then create a user in your name, a students group, then put yourself in the students group

<img width="1212" height="842" alt="image" src="https://github.com/user-attachments/assets/202467ee-cfda-438f-aa13-205f38b08aad" />

<img width="1260" height="837" alt="image" src="https://github.com/user-attachments/assets/29ffe303-ae91-456f-8996-885582c4fce0" />

Connecting user QH to AD account on client machine
<img width="447" height="136" alt="image" src="https://github.com/user-attachments/assets/e4041536-8560-48c8-b3a7-1c772f760791" />
<img width="625" height="306" alt="image" src="https://github.com/user-attachments/assets/199f1b0d-4652-44b4-b31b-05781733e435" />
<img width="782" height="557" alt="image" src="https://github.com/user-attachments/assets/d871e18f-920a-499f-9973-a1f5ba2f0c4b" />



NTP GPO - Changed default ntp server by the belgian one : be.pool.ntp.org
<img width="662" height="612" alt="image" src="https://github.com/user-attachments/assets/1569ec2e-4e53-469e-a2f0-18810c240e4a" />

Password GPO - 
<img width="791" height="562" alt="image" src="https://github.com/user-attachments/assets/2de7cdeb-4573-4aa9-af4e-e8bc3b24ecf6" />

RDP GPO - Students added 
<img width="1215" height="851" alt="image" src="https://github.com/user-attachments/assets/f28d0435-9e7e-4c95-a1e9-e099c6f0c4d7" />





## 5.Questions (AI generated)

1. What does "FSMO" stand for, and what is the concept?

FSMO stands for Flexible Single Master Operations. Active Directory is normally a multi-master system (any domain controller can accept and replicate changes), but a few specific operations cannot safely be handled by multiple DCs at once because it could cause conflicts. For those operations, one DC is designated as the sole authority. There are 5 FSMO roles: two are forest-wide (Schema Master, Domain Naming Master) and three are per-domain (RID Master, PDC Emulator, Infrastructure Master). Each role handles a specific type of operation that must remain consistent across the whole forest or domain.

2. What is a GPO, and what is it for?

A GPO (Group Policy Object) is a collection of configuration settings that Active Directory applies to a defined set of users and/or computers (linked to a domain, site, or Organizational Unit). It's used to centrally manage and enforce configuration across the domain — security settings, password policies, software deployment, scripts, registry settings, permissions, etc. — without having to configure every machine or account manually.

3. Security Group vs. Distribution Group, and Security Group scopes

A Security Group can be used both to assign permissions/rights on resources (files, printers, RDP access, etc.) and as an email distribution list. A Distribution Group can only be used for email distribution — it has no SID, so it cannot be used in access control lists or permissions.

The three possible scopes for a Security Group are:

Domain Local — can contain members from any domain in the forest (or trusted domains/forests), but can only be granted permissions on resources located in the same domain where the group exists. Best used to grant access to local resources.

Global — can only contain members from its own domain, but can be granted permissions on resources in any domain of the forest. Best used to organize users who share a similar function within one domain.

Universal — can contain members from any domain in the forest, and can be granted permissions on resources anywhere in the forest. Most flexible, but membership is stored in the Global Catalog, so it's typically used in larger, multi-domain environments for broader access grouping.