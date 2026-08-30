1.Prerequisite

Delete the ZFS storage by deleting first in datacenter > Storage, then on both hypervisors in disks > ZFS. Check that it disapeared on both Hypervisor level and datacenter level.

Then create a "Directory" type storage on both hypervisors in disks > directory. Give them the same name and same characteristics. Check the "Add to Storage" box so it creates the same link at datacenter level. Now check in datacenter > Storage that you got one entry with the same path both of your hypervisors have.

<img width="1352" height="607" alt="image" src="https://github.com/user-attachments/assets/2c472eb1-466b-47d3-82af-f7d81c7a3928" />

<img width="2432" height="662" alt="image" src="https://github.com/user-attachments/assets/0efbbf16-1cf8-4939-bf75-8099bf6e6cf8" />


2.Windows Installation

3.Domain configuration

4.Managing AD with ADUC Console

5.Questions