1.Prerequisite

Delete the ZFS storage by deleting first in datacenter > Storage, then on both hypervisors in disks > ZFS. Check that it disapeared on both Hypervisor level and datacenter level.

Then create a "Directory" type storage on both hypervisors in disks > directory. Give them the same name and same characteristics. Check the "Add to Storage" box so it creates the same link at datacenter level. Now check in datacenter > Storage that you got one entry with the same path both of your hypervisors have.

<img width="1352" height="607" alt="image" src="https://github.com/user-attachments/assets/2c472eb1-466b-47d3-82af-f7d81c7a3928" />

<img width="2432" height="662" alt="image" src="https://github.com/user-attachments/assets/0efbbf16-1cf8-4939-bf75-8099bf6e6cf8" />


2.Windows Installation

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

3.Domain configuration

Configuring the name of the server (WINLAB-DC01)

COnfiguring the timezone ( Brussels )

Configuring roles and features : Active Directory Domain Service, DNS, DHCP, File Sharing

Windows Updates (critical)

Restart global

Promoted the server to DC : name of the forest stroll.lab, fixed ipv4 : 10.18.0.5/24 



4.Managing AD with ADUC Console

<img width="1016" height="537" alt="image" src="https://github.com/user-attachments/assets/bc9356e5-5efd-4978-84b7-27b4bfed24ef" />

In the users and computers console, create 3 new OU's that will serve as our organizational structure

Then create a user in your name, a students group, then put yourself in the students group

<img width="1212" height="842" alt="image" src="https://github.com/user-attachments/assets/202467ee-cfda-438f-aa13-205f38b08aad" />

<img width="1260" height="837" alt="image" src="https://github.com/user-attachments/assets/29ffe303-ae91-456f-8996-885582c4fce0" />


NTP GPO - Changed default ntp server by the belgian one : be.pool.ntp.org
<img width="662" height="612" alt="image" src="https://github.com/user-attachments/assets/1569ec2e-4e53-469e-a2f0-18810c240e4a" />




5.Questions