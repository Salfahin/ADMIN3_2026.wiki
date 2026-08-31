The wiki page of lab1 will contain the configuration of hyp1802 and the "debian2" vm since the documentation was not made during the first lab.

## 1.Firewall Install and Setup

The following part will contain no screenshot since it was made before this part of the wiki.

Turn the firewall VM ON and skip trough every step of the pfsense install. The WAN interface should be the interfacde stuWan.
pfsense will ask you to buy a license or to install CE version. Proceed with the installation of the CE version.

I Had many troubles with this step sinc everytime i tried to install it, it would crash and the boot system of the vm would boot on an empty partition.
To fix the issue, i had to manually boot on the install device by changing the boot disk, then i installed the "previous stable version" instead of the new one when asked.
It solved the issue for me.

Once you arrive on the interface of the CE version, link the interfaces as follow : 
WAN : stuwan -> vtnet0
LAN : stuMgm -> vtnet1
OPT1 : stuVmNet -> vtnet2 (for now it's just vtnet2)

Then, still in the CLI, assign ip addresses to every interfaces. You need to always disable DHCP, never put an IPV6.

When configuring WAN, you'll be asked to assign an Ip as gateway
When configuring LAN, just press enter when asked

<img width="836" height="385" alt="image" src="https://github.com/user-attachments/assets/1db79684-d323-459c-a9ee-8bf1e58cc17b" />
<img width="872" height="442" alt="image" src="https://github.com/user-attachments/assets/21b39ea9-9565-4ddc-bb86-50b1382cf782" />

(Those screenshots are coming straight from the labs manual since i didn't have my own screens)

Once all your interfaces have the right IP's assigned, you should be able to access the GUI frrom a web browser using the ip you've given to your LAN interface. From now on, the screenshots will be my own.
go to interfaces and rename your vtnet1 and vtnet2 interfaces as MGM and LAN for more clarity
 
<img width="1337" height="222" alt="image" src="https://github.com/user-attachments/assets/890fb80a-dd11-474a-a698-70928c29204b" />

Then create a new vlan in the vlan tab as follows : 
<img width="1082" height="625" alt="image" src="https://github.com/user-attachments/assets/d244a4bd-3957-4184-ae02-0abef6f87750" />

In the "Interface assignements", Create the OPT2 interface and link it to the vlan you just created

<img width="1292" height="327" alt="image" src="https://github.com/user-attachments/assets/9424b4a3-5fe0-4587-8f33-302782f34b28" />

Click on it and configure it as shown : 

<img width="1497" height="1015" alt="image" src="https://github.com/user-attachments/assets/24b2769b-14e3-433d-9768-0e0d40bdf6b9" />

In firewall > Rules, create a rule for the OPT2 Interface that allows "pass" on "any" protocol from "any" source to "any" destination 
<img width="1487" height="852" alt="image" src="https://github.com/user-attachments/assets/856b6d62-0550-4b50-bf80-4bcff4075aed" />
<img width="1501" height="412" alt="image" src="https://github.com/user-attachments/assets/c6bfc3ab-6e17-48a4-b6ec-a6583e3fb674" />

Then, in DHCP > DHCP Server, configure your pool as follows : 
<img width="1562" height="1041" alt="image" src="https://github.com/user-attachments/assets/a84dd872-0518-4356-82ad-c41597a4d232" />

If Kea DHCP is not your DEFAULT, follow the link on the page and update the defaul to KEA DHCP

The initial configuration of your pfsens firewall is now ready

## 2. Promox install on hyp1802

<img width="991" height="746" alt="image" src="https://github.com/user-attachments/assets/fbe2a12e-4d1d-40f0-ac51-faf0521986f1" />

First, we need to install promox on our hypervisor. Choose graphical installation for clearer steps.

<img width="1035" height="696" alt="image" src="https://github.com/user-attachments/assets/3a0ecde6-44ef-4f0c-85c0-429974a5ab30" />

Make sure to choose the right disk space. In this case, we need the 8GB disk as shown on the screenshot.

Enter your timezone and management credentials (email + pwd).

For the basic network informations , make sure the interface is the one of StuMgm bridge as shown in the "Hardware" tab of your main hypervisor.
<img width="1062" height="605" alt="image" src="https://github.com/user-attachments/assets/def0216c-e5f1-49c5-8fd0-51079ce2d92c" />

The FQDN (Hostname) should be hypsGID.lab.ephec-ti.be
Make sure the Ip, gateway and DNS are configured correctly (Hypervisor1 Ip is 172.31.80.GID, in screenshot it is hypervisor2 configuration)
<img width="965" height="485" alt="image" src="https://github.com/user-attachments/assets/5469de0e-e0ac-4bd7-9e8b-5c49dd373c77" />

Ignore the low space warning and proceed to the install

Once the install is done, the hypervisor will restart and you will be able to access it via the ip adress on a web browser (ex : 172.31.80.GID:8006)
You'll get to the loggin page of your newly installed proxmox. enter your credentials as follow : 
<img width="656" height="342" alt="image" src="https://github.com/user-attachments/assets/b3cc9909-31a3-4a8a-aca5-66ad2adbd89f" />

## 3. Setup of the Hypervisor

<img width="1327" height="582" alt="image" src="https://github.com/user-attachments/assets/4b26fc14-0527-4b8f-a226-f2f94977539c" />

Go to the network tab of your hypervisor and create a new Linux Bridge called vmnets. Make sure it is VLAN aware and linked to the interface of StuVmNet. No ip is needed at this point.

<img width="805" height="432" alt="image" src="https://github.com/user-attachments/assets/3898f5cf-6873-4a9c-9b08-d7f068f0c9ea" />

Then, in the disk tab, go to ZFS and create a new one 
<img width="1156" height="697" alt="image" src="https://github.com/user-attachments/assets/625e747f-f330-456a-a7bf-3189088b0309" />

Use the configuration shown in the following screenshot 
<img width="992" height="542" alt="image" src="https://github.com/user-attachments/assets/010d1435-027f-41c1-a3e1-b51b88b395e9" />

Then go to local storage under your hypervisor, ISO Images, ADD FROM URL, and enter the following link 
https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.6.0-amd64-netinst.iso
Name the image : debian-13.6.0-amd64-netinst.iso
<img width="1832" height="802" alt="image" src="https://github.com/user-attachments/assets/42940895-6fef-4264-8970-f34265b1cc75" />

You are now set to deploy VM's inside your hypervisor.

## 4. Validation 

In your network tab, create a vlan as shown : 

<img width="1762" height="846" alt="image" src="https://github.com/user-attachments/assets/ae9be960-8f51-435b-b060-24b4409d4d8d" />

Then try to ping it from the shell console of your hypervisor you should have a successfull ping


<img width="747" height="329" alt="image" src="https://github.com/user-attachments/assets/627242dd-97e2-49b0-b02f-2021890ecc73" />

Then deploy a VM with the follwoing parameters :

<img width="887" height="325" alt="image" src="https://github.com/user-attachments/assets/3d942e89-c70b-4dcc-8dad-aff9fa15b74e" />

<img width="890" height="392" alt="image" src="https://github.com/user-attachments/assets/78e899cb-3110-4087-ae2f-079789c07e2f" />

<img width="892" height="202" alt="image" src="https://github.com/user-attachments/assets/b4038b1a-7dfa-49ef-b03b-2e38c327d295" />

<img width="672" height="161" alt="image" src="https://github.com/user-attachments/assets/604ca419-6d92-4d67-a757-ac51838ed67f" />

<img width="892" height="272" alt="image" src="https://github.com/user-attachments/assets/7585e43f-6a0d-4b6a-a1d8-30c648816c5e" />

<img width="887" height="616" alt="image" src="https://github.com/user-attachments/assets/f3bb320a-2376-4da1-b494-8ff6bb3fd179" />


