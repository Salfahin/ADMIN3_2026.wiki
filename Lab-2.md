1.Prerequisite

Setup a second hypervisor by following the lab1 page
Setup a second VM followingg the lab1 page

WARNING : The second VM (debian2) has reduced storage (6gb instead of 8gb) due to a lack of storage on the ZFS

2.Network preparation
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



3.Creation of the cluster

From Datacenter > Cluster, create a new cluster
<img width="1247" height="417" alt="image" src="https://github.com/user-attachments/assets/3c641d43-ba71-4283-bbc3-cd423bec6c6f" />

<img width="1897" height="722" alt="image" src="https://github.com/user-attachments/assets/f735e098-bdfa-4cc6-a435-ab4fa98b08a0" />

Use copied information from the "Join Cluster" on Hyp1 to join the cluster on Hyp2. You will need Hyp1 root password

4.Configuring the SAN

5.Validation

