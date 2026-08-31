## 1.Prerequisite

Setup a second hypervisor by following the lab1 page
Setup a second VM followingg the lab1 page

WARNING : The second VM (debian2) has reduced storage (6gb instead of 8gb) due to a lack of storage on the ZFS

## 2.Network preparation
2.1 HYP1801
<img width="957" height="212" alt="image" src="https://github.com/user-attachments/assets/9f8855aa-de6c-419b-aeef-15f7abaafbbf" />
<img width="766" height="131" alt="image" src="https://github.com/user-attachments/assets/a82144bb-bd1e-4b94-b33d-c1f8d2cdec15" />

2.2 HYP1802
<img width="955" height="182" alt="image" src="https://github.com/user-attachments/assets/ceb88547-e573-42f1-ba28-f22ef67a6c7b" />
<img width="745" height="125" alt="image" src="https://github.com/user-attachments/assets/c2130905-1698-413d-8d71-939b2534f156" />

This will serve as reference for interfaces

Then you need to setup 3 new bridges on both your hypervisors:
your Hyp1 config should look like that : 
<img width="1827" height="507" alt="image" src="https://github.com/user-attachments/assets/ab5e0172-39b3-46c3-b275-94a4a229e5fc" />

your hyp 2 config should look like that : 

<img width="1687" height="535" alt="image" src="https://github.com/user-attachments/assets/7cd8375b-e4a9-4ab1-b609-5e06beebeb0b" />

WARNING : for both ens21 interfaces, MTU needs to be edited from 1500 (default) to 9000



## 3.Creation of the cluster

From Datacenter > Cluster, create a new cluster
<img width="1247" height="417" alt="image" src="https://github.com/user-attachments/assets/3c641d43-ba71-4283-bbc3-cd423bec6c6f" />

<img width="1897" height="722" alt="image" src="https://github.com/user-attachments/assets/f735e098-bdfa-4cc6-a435-ab4fa98b08a0" />

Use copied information from the "Join Cluster" on Hyp1 to join the cluster on Hyp2. You will need Hyp1 root password
When Hypervisor1802 was added to the cluster, I had a bug where everything went offline and had to force a complete shutdown of the hypervisor. When restarting, every service when back up normally and the synchronisation was complete. It seemed to be a problem with the pve cluster service.

<img width="1497" height="380" alt="image" src="https://github.com/user-attachments/assets/8186454e-82e7-4a1d-9fec-29daf068cff9" />

In the datacenter options, specify that the migration bridge must be use for migrations : 

<img width="957" height="551" alt="image" src="https://github.com/user-attachments/assets/95b8cae4-aff4-47c5-88ff-805e606c4865" />


## 4.Configuring the SAN

Create a new ISCSI :
<img width="966" height="422" alt="image" src="https://github.com/user-attachments/assets/33fb9272-0f92-46ae-805d-d3381f9c6b5a" />

Portal must be the 10.250.0.2+hypID (group 18 is on hyp04) so it's 204. the target must be the one of your group so target 18. Node is set to ALL ( no restrictions)

In the same tab, create a new LVM as follows : 

<img width="820" height="490" alt="image" src="https://github.com/user-attachments/assets/dd800c3e-ebc0-4e0b-b489-8c4bdb3ccea9" />

The iscsi created just before serves as base storage, volume is set by the group ID, the shared option is checked and node is set to all (no restrictions)

## 5.Validation

To be able to validate that your VM's can migrate correctly, you need to have them ON, then click on migrate and select the LVm storage.
After migration, check that your vm's can still pingg each others

<img width="762" height="345" alt="image" src="https://github.com/user-attachments/assets/ab6bd9ec-56c4-483d-b97b-cd1eeed923a6" />

Afin de pouvoir migrer la VM correctement il faut avoir terminer l'installation de l'os debian et supprimer le disque local 


