# Hardware

## S1

* **Lenovo System X 3250 M6** 3633EXG (chassis: 3633AC1); S/N: S412HWD; IMM2 MAC 23S3CE1A118BAA2
* 240GB SSD 01GT771 (2x)
* 1TB HDD 81Y9791; S/N ZBS1FDSV

## S2

* **Lenovo System X 3250 M6** 3633EXG; S/N: S40LTE8
* 240GB SSD (2x);
* 1 TB HDD 81Y9791 (to be installed)

# IPs
* 185.193.25.51 - techec web
* 185.193.25.52 - lt-s1 IMM2 (to be allocated)
* 185.193.25.53 - lt-s1 dom0 (to be allocated)
* 185.193.25.54 - lt-s2 dom0
* 185.193.25.55 - techec dom0
* 185.193.25.56 - lt-s2 IMM2
* 185.193.25.57 - techec IMM2 _currently not working_
* 185.193.25.77
* 185.193.25.78
* 185.193.25.79

# Installation

## BIOS
* Boot Manager
* Add Boot Option -> Generic Boot Option -> USB Storage
* Change Boot Order -> (move USB to top using +/- keys)
* System Settings -> Storage -> MegaRAID <ServeRAID M1210> Configuration Utility -> Main Menu
* Drive Manager -> make all SSD drives "Unconfigured Good"
* Configuration Management -> Create Virtual Drive (ignore JBOD message)
* Select Drives -> Select Media Type: SSD -> Choose Unconfigured Drives -> Check All -> Apply Changes
* Save Configuration
* (back to main BIOS)
* Network -> Network Device List (first device) -> IPv4 -> Configured, Enter IPs -> Save
* (back to main BIOS)
* Integrated Management Module
* DHCP Control -> Static IP as provided by datacenter

## Disks

Partitioning:
* 1GB EFI system partition
* 4GB dom0 ext4 /
* 2GB swap
* remaining LVM

## Virtualization

    apt-get update && apt-get install xen-system xen-tools

## Software

    apt-get install smartmontools

## Networking
Add network bridge:

    brctl addbr xenbr0

/etc/network/interfaces

    auto lo
    iface lo inet loopback
    
    iface eno1 inet manual
    
    auto xenbr0
    iface xenbr0 inet static
       address 185.193.25.5X
       netmask 255.255.255.0
       gateway 185.193.25.1
       dns-nameservers 185.38.164.2 185.38.165.2
       bridge_ports eno1
    
    auto eno2
    iface eno2 inet static
        address 192.168.0.1
        pointopoint 192.168.0.2

## Lower grub menu timeout
/etc/default/grub

    GRUB_TIMEOUT=1

## dom0 memory limits
/etc/default/grub.d/xen.cfg

    GRUB_CMDLINE_XEN="dom0_mem=2048M,max:2048M"

    update-grub

/etc/xen/xend-config.sxp

    (dom0-min-mem 2048)
    (enable-dom0-ballooning no)

## Disable hibernation
/etc/default/xendomains

    XENDOMAINS_RESTORE=false
    XENDOMAINS_SAVE=""

## Root login via SSH
/etc/ssh/sshd_config

    PermitRootLogin yes

## Create LVM Volume Groups ##

Find out which volume is which disk

    fdisk /dev/sda
    (p)
    fdisk /dev/sdb
    (p)

Using the information obtained above, create volume groups. Values below are S1.

    vgcreate vg-hdd /dev/sda1
    vgcreate vg-ssd /dev/sdb4
    vgdisplay

## Create LVM Logical Volumes

    lvcreate -n lvm-hdd -L 931.50G vg-hdd
    lvcreate -n lvm-sdd -L 216.06G vg-ssd

## Check LVM free space
    lvdisplay

## Create VMs

Note: debootstrap takes a while to install the guest system. Do not abort.

Note: network configuration will have to be modified in /etc/network/interfaces to specify netmask and gateway.

### lt-s1
    xen-create-image --ip 185.193.25.51 --lvm lvm-ssd --hostname pg-web --memory 29G --vcpus 8 --noswap --size 216G

### lt-s2
    xen-create-image --ip xxx --lvm lvm-ssd --hostname pg-db2 --memory 22G --vcpus 8 --noswap --size XXG

    xen-create-image --ip xxx --lvm lvm-ssd --hostname pg-prpnet --memory 8G --vcpus 2 --noswap --size XXG

    xen-create-image --ip xxx --lvm lvm-ssd --hostname pg-dev --memory 4G --vcpus 2 --noswap --size XXG

## Autostart VM on reboot
    mkdir -p /etc/xen/auto
    cd /etc/xen/auto
    ln -s /etc/xen/pg-web.cfg .

## Start a VM
    xl create /etc/xen/pg-web.cfg

## List running VMs
    xl list

## Access VM console
    xl console [name]

To detach from console, use Ctrl+]

## Install packages
### pg-web
    apt-get install mc apache2 mysql-server python perl build-essential php-cli php-gmp php-bcmath php-memcache php-memcached memcached dos2unix p7zip-full ntp zip bzip2

# RAID/disk status
    /opt/MegaRAID/storcli/storcli64 /c0 show