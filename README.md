# nas-troubleshooting-case-study
Documentation of a 20-minute critical infrastructure fix: Bridging TrueNAS Scale across a 5-router topology.
# Case Study: Rapid Integration of 14TB NAS in Virtualized Linux Environment

**Incident Date:** January 2026  
**Time to Resolution:** < 20 Minutes  
**Role:** Principal Systems Architect  
**Host Environment:** Linux Mint (Cinnamon) running Oracle VirtualBox  
**Guest Environment:** TrueNAS Scale  

## 1. The Challenge
I needed to integrate a physical **14TB Hard Drive** (`/dev/sda`) containing critical data into a virtualized **TrueNAS Scale** instance. 
* **Constraint 1:** The host OS (Linux Mint) locked the drive permissions, preventing direct VM access.
* **Constraint 2:** A conflict between KVM (Kernel-based Virtual Machine) and VirtualBox prevented the hypervisor from accessing AMD-V extensions (`VERR_SVM_IN_USE`).
* **Constraint 3:** The lab operates on a segmented network (multiple routers), causing visibility issues between the host (`192.168.5.x`) and client devices (`192.168.1.x`).

## 2. The Implementation Steps

### Phase 1: Storage Passthrough (Raw Device Mapping)
To bypass the host file system and give TrueNAS direct ZFS control over the 14TB drive, I created a raw VMDK pointer.

**1. Permission Fix:**
The host user did not have access to the raw block device.
```bash
sudo usermod -aG vboxusers $USER
# Log out and back in required
2. Raw Disk Creation:I mapped the physical block device /dev/sda to a virtual disk file.Bashsudo VBoxManage createmedium disk --filename ~/truenas-sda-14tb.vmdk --format VMDK --variant RawDisk --property RawDrive=/dev/sda
3. VM Attachment:Attached the raw disk to the TrueNAS SATA controller.BashVBoxManage storageattach "nas" --storagectl "SATA" --port 1 --device 0 --type hdd --medium ~/truenas-sda-14tb.vmdk
Phase 2: Hypervisor Conflict ResolutionVirtualBox failed to start with VERR_SVM_IN_USE because the Linux KVM module had seized the virtualization hardware.The Fix:I unloaded the conflicting kernel modules to free up the AMD-V extensions.Bashsudo modprobe -r kvm_amd
sudo modprobe -r kvm
Verification: lsmod | grep kvm returned empty, confirming the hardware was free for VirtualBox.Phase 3: Network Engineering (Bridged Adapter)The default NAT configuration isolated the NAS on a 10.0.2.x subnet, making it invisible to the rest of the lab.1. Bridged Configuration:Adapter Type: Bridged AdapterPhysical Interface: wlx... (WiFi) / eth0 (Ethernet)Promiscuous Mode: Allow All (Essential for TrueNAS to handle its own ARP packets)2. Static Routing:Using the TrueNAS Console (Option 1), I configured a static IP outside the DHCP range to ensure persistence.Host Subnet: 192.168.5.xNAS Static IP: 192.168.5.75Gateway: 192.168.5.1Phase 4: ZFS & SMB ConfigurationOnce connectivity was established:ZFS Pool: Created a single-disk Stripe pool (backup) using the passed-through 14TB drive.Dataset: Created a child dataset with ACL Mode: Restricted.SMB Share: Enabled SMB service and created a share path /mnt/backup/data.User Auth: Created a dedicated SMB user simrat to match client credentials.3. Troubleshooting LogError CodeRoot CauseResolutionVERR_ACCESS_DENIEDUser lacked read/write permission on /dev/sdaAdded user to disk and vboxusers groups.VERR_SVM_IN_USEKVM kernel module locked the CPU virtualization extensionsRemoved kvm_amd module via modprobe.NT_STATUS_HOST_UNREACHABLEDouble-NAT prevented SMB visibilitySwitched from NAT to Bridged Networking; resolved subnet mismatch between 192.168.5.x and 192.168.1.x.4. Final OutcomeThroughput: Direct disk access achieved near-native I/O speeds.Visibility: NAS is pingable and mountable from both Linux (smbclient //192.168.5.75/backup) and Windows clients.Resilience: Configuration persists across reboots with static IP addressing.
