# Proxmox snippets

This is a collections of **Proxmox** snippets. **Proxmox** is a great virtualization environment, moreover is Debian based and that's my favorite distro. It can compete and replace VMWare ESXi and other commercial products, but for a production grade setup maybe you need to know limitations and tricks (that you cannot find on Promox Support Forum and, in some cases, not even on the web).

## Snippets on the web

* [How to Use Proxmox VE (PVE) firewall. Basics about PVE firewall](https://dannyda.com/2021/10/10/how-to-use-proxmox-ve-pve-firewall-ipset-alias-security-group-etc-basics-about-pve-firewall/)
* [Awesome Proxmox VE](https://github.com/Corsinvest/awesome-proxmox-ve)
* [Dark theme for pre-7.4 versions (for 7.4+ it's native)](https://github.com/Weilbyte/PVEDiscordDark)

## My snippets

### Installation on Debian 11

This guide on Proxmox Wiki is mostly useful for this purpose:
[Install Proxmox VE on Debian 11 Bullseye](https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_11_Bullseye)

But it log warning in journal during shutdown because the pvestatd (status daemon) will check the configured storages... in case of BTRFS, it will find the filesystem already unmounted. So you can find errors like this in your journal:

```
pvestatd[1369]: '/mnt/backup' is not a btrfs file system
```
So you need to create a drop-in the systemd unit pvestatd.service, telling systemd to deactivate block devices AFTER pvestatd.

```
sudo systemctl edit pvestatd.service
```
Specify:

```
[Unit]
After=blk-availability.service
```

### Linux VM won't shutdown

It's really easy for that to happen! I read on PBS, Stackoverflow and so on that many people ask for help for Linux VMs not properly doing shutdown. The Proxmox VE itself will take minutes to shutdown and the VMs will be hard powered off and leaved in a non clean state with the risk of data loss.

You can find messages like this in the journal (of PVE no VM!):

```
QEMU[2754565]: kvm: terminating on signal 15 from pid 2792482 (task UPID:pve:002A9C22:0531CB72:642969A4:qmshutdown:103:root@pam:)
```

First of all, you need ACPI and/or QEMU Guest Agent. In case of ACPI, you need to have ACPI enabled (so remove any "apci=off" from the kernel command line) and install acpid with a proper power down button script. In the case of Debian or derivatives (Ubuntu, Kali, Grml...) you can install apcid and acpi-support-base packages:

```
sudo apt-get install apcid acpi-support-base
```
Also check that apcid daemon is up and running.

If you want to use QEMU Guest Agent, you need DBUS and systemd user login management. If you use a Debian or derivatives:

```
sudo apt-get install dbus
sudo systemctl unmask systemd-logind
sudo systemctl start systemd-logind
```
Happy shutdown :-)

## Credits

Andrea Tuccia [@wildstray](https://github.com/wildstray/wildstray)

[https://www.linkedin.com/in/lonewolf/](https://www.linkedin.com/in/lonewolf/)

Free and Open Source Software. Free as in freedom, not free as in free beer. I'm available (and actively looking for) a job were to be appreciated and valued (and properly paid).