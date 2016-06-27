Taken from "http://gloriouseggroll.tv/arch-linux-efi-install-guide/" all credit for the tutorial needs to be directed to gloriouseggroll.

——————————-
TABLE OF CONTENTS:

PART 1: Preparation and Disk Partitioning

Preparation
-Items necessary
-Downloads necessary
-Details regarding enabling EFI mode via BIOS
-Details regarding booting from USB in EFI mode
-Verifying internet connectivity
-Verifying EFI mode is enabled

Disk Partitioning
-Finding all available drives
-Wiping the existing partition table
-Creating boot partition and the difference between EF00 and EF02 Hex codes
-Creating swap partition, the swap debate, choosing a swap size, and the swap 8200 hex code
-Creating root and home, the differences between them, and choosing whether to keep them on the same partition
-Telling linux which file systems to use for our partition

PART 2: Installing Arch and Making it Boot

-Mounting our partitions
-Setting up our Arch repository mirrorlist
-Installing the Arch base files
-Generating an fstab file
-Language
-Time
-Hostname
-Enabling multilib and Arch AUR community repositories
-Root password and user setup
-Setting up sudoers
-Adding bash-completion
-Installing the bootloader
-Creating the bootloader config file
-Enabling microcode for Intel processors
-Installing video card drivers

PART 3: Making it user friendly and adding a desktop environment

-Enabling internet connection
-Installing touchpad support
-Installing 3D support
-Installing X server display manager
-Installing a desktop manager
——————————-

***PART 1: Preparation and Disk Partitioning***

Preparation:

-Items necessary
1. A 4gb or higher USB stick

-Downloads necessary
2. Arch linux ISO image
https://www.archlinux.org/download/

For creating bootable usb on windows
3. Rufus

For creating bootable usb on linux
3a.

sudo dd if=/path_to_arch_.iso of=/dev/sdX

(sdX being your USB stick. You can find this withthe command: lsblk)
-Details regarding enabling EFI mode via BIOS
If you are not sure if your computer is booted/can boot in UEFI/EFI mode, check your motherboard manual. It will tell you how to enable it in the BIOS.

-Details regarding booting from USB in EFI mode
You will also need to plug in your new Arch USB stick, then reboot and either go in to your bios and set it as the first boot device, or use the hot key the motherboard specifies during booting to access the boot menu, then select the USB stick as the boot device from that menu. My boot device key is F11, and my BIOS access key is DEL.

Ok, so we have our USB stick, we plug it in. We boot into the USB stick. We select the first option that reads something like “Arch Linux archiso x86_64 UEFI USB”

We are now at a screen that reads
root@archiso ~ #

-Verifying internet connectivity
Before we do anything, we need to confirm we have an internet connection, and that we are actually in EFI mode. I use a wired connection, so linux should auto-detect it. I will post a wifi connection sublink when I am able to make it, for now we are going to just use our LAN connection. Test it by typing:


ping -c 3 www.google.com

if you get a response, your internet is working properly.
-Verifying EFI mode is enabled
Now test if we are using UEFI mode by typing:

efivar -l

if it spits out a list of stuff (uefi variables) then you are using UEFI mode.
——————————-
Disk Partitioning:
-Finding all available drives
First I need to set up my partitions. I wiped my current partitions to make a fresh install using the whole drive. I need to find out which partitions I want to use, by typing:

lsblk

This shows me all of the drives availabe.
In my case, I have 3 drives
sda 238.5GB- this is my 256gb ssd drive
–sda1 – Existing Partition on drive
sdb 931.5GB- this is my 1tb storage drive
–sdb1 – Existing Partition on drive
sdc – this is the usb stick im using to install arch
–sdc1 – Existing Partition on drive

These are known to the system as /dev/sda, /dev/sda1, /dev/sdb, /dev/sdb1 and so forth.

-Wiping the existing partition table
For me, /dev/sda is the drive I want to install linux on, which I will be wiping/deleting partitions from. I need to “zap” the current partition table so that I can re-write it as a GPT partition table

***PLEASE NOTE: THIS WILL WIPE THE ENTIRE DRIVE**

gdisk /dev/sdX (x representing your drive. mine is sda)
x
z
y
y

boom. zapped.
-Creating boot partition and the difference between EF00 and EF02 Hex codes
Now to create my new partitions. So lets start partitioning:

cgdisk /dev/sdX

Any key to continue
Note: the order you create the partitions is the order they will be listed in, so if I create three partitions in order such as boot, swap, root, home on /dev/sda, then “lsblk” again, they will be listed as:
sda
-sda1 (our boot partition)
-sda2 (our swap partition)
-sda3 (our root partition)
-sda4 (our home partition)

I’m going to create my boot partition first. I am using EFI, so EF00 will be our hex code (NOT EF02. I’ve racked my brain over this error before trying to figure out why EFI system wouldn’t boot). I generally dedicate 1Gb (1024MiB) of space to the boot sector so that I have room to breathe in case I need to change anything or add multiple boot kernels, although arch wiki recommends only 200-300Mb. I also will name it “boot”.

[New] Press Enter
First Sector: Leave this blank ->press Enter
Size in sectors: 1024MiB ->press Enter
Hex Code: EF00 press Enter
Enter new partition name: boot ->press Enter
Note the 1007KiB existing before the boot partition we just made. This is where the Protective MBR is, and is present on all GPT partition tables. This cannot be removed/deleted. (This is yet another thing I’ve racked my brain over in the past while trying to create boot partitions). It is OK to ignore.

Now, arrow down to the next free space available, then go to [New] again.

-Creating swap partition, the swap debate, choosing a swap size, and the swap 8200 hex code
To swap, or not to swap, that is the question. There has always been a debate on whether or not to create a swap partition when using an SSD or if you have a large amount of memory.

Short Answer: Yes. Always create a swap partition.

Detailed Explanation:
The way the Linux kernel works, swap isn’t only used when you have exhausted all physical memory. The Linux kernel will take applications that are not active (sleeping) and after a period of time, move the application to swap from real memory. The result is that when you need that application, there will be a momentary delay (usually just a second or two) while the application’s memory is read back from swap to RAM.

If you’re running a laptop or a desktop that you might want to put in ‘hibernate’ mode (Suspend to Disk), then you always want at least as much swap as you have memory. The swap space will be used to store the contents of the RAM in the computer while it ‘sleeps’. Additionally, this allows you to put inactive applications to “sleep”, giving your active applications access to additional RAM.

In the unlikely event that you run out of RAM – perhaps opening a big file, perheps a long running tab in firefox, it doesn’t matter, in that event your kernel OOM killer will kick in and start killing applications to get memory back. From a developer perspective, you also need to have substantial swap space if you are running Java/Java apps.

References:
http://serverfault.com/questions/5841/how-much-swap-space-on-a-high-memory-system
http://askubuntu.com/a/49130

Ok, I’ll create a swap partition, but how big?
Do I want hibernation?

Here is the Redhat preferred reference table for linux swap partition sizes:
(Note: Redhat is another Linux Distribution, however linux partitions are utilized the same across all distros)

Amount of RAM in the system Recommended swap space Recommended swap space
if allowing for hibernation
————————— —————————- —————————
2GB of RAM or less 2 times the amount of RAM 3 times the amount of RAM
2GB to 8GB of RAM Equal to the amount of RAM 2 times the amount of RAM
8GB to 64GB of RAM 0.5 times the amount of RAM 1.5 times the amount of RAM
64GB of RAM or more 4GB of swap space No extra space needed

In my case I have 16GB of RAM, and wish to use hibernation, so I will create a 24GB Swap drive (16*1.5=24), and of course name it “swap”.

[New] Press Enter
First Sector: Leave this blank ->press Enter
Size in sectors: 24GiB ->press Enter
Hex Code: 8200 ->press Enter
Enter new partition name: swap ->press Enter

Ok, boot and swap: done.
-Creating root and home, the differences between them, and choosing whether to keep them on the same partition

Root:
Last I’m going to create my root partition. I normally don’t create a home partition, I just store /home inside the root partition since I prefer to not have to worry about the partition size for /home being limited. However
I will explain both for the sake of user options.

What is the difference?
Root-
In comparison to windows, Root is like your C: drive. Generally you don’t wanna mess with anything inside it unless you know what you’re doing.

Home-
Home is where your user files are stored. In windows that would be C:\Users\Someusername, which would then contain My Documents, Downloads, Pictures, Videos etc. All of the folders pertaining to that user. Some may
prefer to have /home on a seperate partition for security or storage sake.

Alright, so what size do I need to make them?

If you are only using root, and storing /home inside of it, you can create root using all of the default values (except giving it the name of “root”) for the new partition options by just pressing Enter.

If you are creating a seperate /home partition, arch wiki recommends the root partition be 15-20GB, and that the /home partition be whatever size you like (I would use the remainder of the disk). You can do this by first creating the root partition, and specifying 20GiB when choosing the size, naming it “root” (all other options just press Enter), then creating the home partition again using all default options and naming it “home”.

Arrow down to the next free space available, then go to [New] again.

For root with /home inside:

[New] Press Enter
First Sector: Leave this blank ->press Enter
Size in sectors: Leave this blank ->press Enter
Hex Code: Leave this blank ->press Enter
Enter new partition name: root ->press Enter
For root with seperate /home partition:

[New] Press Enter
First Sector: Leave this blank ->press Enter
Size in sectors: 20GiB ->press Enter
Hex Code: Leave this blank ->press Enter
Enter new partition name: root ->press Enter

Arrow down to the next free space available, then go to [New] again.

[New] Press Enter
First Sector: Leave this blank ->press Enter
Size in sectors: Leave this blank ->press Enter
Hex Code: Leave this blank ->press Enter
Enter new partition name: home ->press Enter

Arrow over to [Write] to save your new partitions, hit enter, type “yes”, hit enter again.
Lastly, Arrow over to [Quit] and press enter.
Reboot
-Telling linux which file systems to use for our partition

I now need to let linux know the file system for our partitions. For EFI with GPT, boot needs to be Fat32. For swap we simply use mkswap. The rest are default ext4 file systems:

mkfs.fat -F32 /dev/sda1
mkswap /dev/sda2
swapon /dev/sda2
mkfs.ext4 /dev/sda3
mkfs.ext4 /dev/sda4

root and home done.
——————————-
***PART 2: Installing Arch and Making it Boot***
-Mounting our partitions
Ok, so we have our partitions. We need to mount them.

mount /dev/sda3 /mnt
mkdir /mnt/boot
mkdir /mnt/home
mount /dev/sda1 /mnt/boot
mount /dev/sda4 /mnt/home
-Setting up our Arch repository mirrorlist
Before we initiate the install process let’s select the closest mirror so that you get the best speed while downloading packages. I’ve found the easiest method to do this came via the arch wiki.
Make a backup:

cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.backup

Now, instead of going through the list with nano and trying to scroll down a million mirrors, we’re going to do something different. Run the following sed line to uncomment every mirror:

sed -i 's/^#Server/Server/' /etc/pacman.d/mirrorlist.backup

Lets sort that backup. This command will run a check for the top 6 mirrors you have the best connection to, and leave them uncommented while commenting out the rest:

rankmirrors -n 6 /etc/pacman.d/mirrorlist.backup > /etc/pacman.d/mirrorlist

-Installing the Arch base files
Now we install the arch base files and development files. This will take some time.

pacstrap -i /mnt base base-devel

For any options that come up just press enter or type y and press enter
-Generating an fstab file
and now we generate our fstab file

genfstab -U -p /mnt >> /mnt/etc/fstab

now edit it to make sure an entry is listed for each partition. by typing

nano /mnt/etc/fstab

check to see if there is an entry in fstab for swap since we are here. if there is, it should look something like:
/dev/sda2 none swap defaults 0 0
or
UUID=some-crazy-long-random-id none swap defaults 0 0
if you have an SSD hard drive that has TRIM support, change defaults to defaults,discard:
/dev/sda2 none swap defaults,discard 0 0

save and exit with ctrl+o, ctrl+x

Now we are going to chroot into our newly installed system and begin to configure its booting, time, and language

arch-chroot /mnt

-Language
Create locale file:

nano /etc/locale.gen

Uncomment your locale. I uncommented en_US.UTF-8. You can search the file for it by typing ctrl+W, type en_US.UTF-8, hit enter, then uncomment it and press ctrl+x to exit
Now generate that locale by typing:

locale-gen

and then set it as your language with:

echo LANG=en_US.UTF-8 > /etc/locale.conf
export LANG=en_US.UTF-8

-Time
List the available time zone info with

ls /usr/share/zoneinfo/

Then link the appropriate one via something like:

ln -s /usr/share/zoneinfo/your-time-zone > /etc/localtime

Mine for example was:

ln -s /usr/share/zoneinfo/America/New_York > /etc/localtime

Now the hardware clock:

hwclock --systohc --utc

-Hostname
This is the name of your machine, when used it will show @hostnameyoupick. I used shittywok because southpark ;x.

echo shittywok > /etc/hostname
-Enabling multilib and Arch AUR community repositories
If you are running a 64bit system then you need to enable the multilib repository. Open the pacman.conf file using nano:

nano /etc/pacman.conf

Scroll down and un-comment the multilib repo:

[multilib]
Include = /etc/pacman.d/mirrorlist

While we are still inside pacman.conf file, let’s also add the AUR repo so we can easily install packages from AUR. Add these lines at the bottom of the file:

[archlinuxfr]
SigLevel = Never
Server = http://repo.archlinux.fr/$arch

then save and close, and update with:

pacman -Sy

optionally, update the system with -Syu instead
-Root password and user setup
First set a password for root with:

passwd
Now add a default user with:

useradd -m -g users -G wheel,storage,power -s /bin/bash someusername
and set a pass for that user:

passwd someusername

-Setting up sudoers
Now we have to edit the sudoers file to give this user the much needed sudo powers. Don\92t open this file with a regular editor; it must be edited with visudo command.

EDITOR=nano visudo

Uncomment:

%wheel ALL=(ALL) ALL

And we’re going to make sudoers require typing the root password instead of their own password by adding:

Defaults rootpw

Save and close the file.
Lastly we’re going to install bash-completion which makes it easier with auto-complete of commands and package names.

pacman -S bash-completion

-Installing the bootloader
Now to actually make our install boot without a usb drive.
First we need to double check to see if our EFI variables have already been mounted or not

`mount -t efivarfs efivarfs /sys/firmware/efi/efivars`

If this says already mounted just ignore and keep following this guide.
As we are doing an UEFI installation of archlinux we are going to use Gummiboot as our boot manager, which has now been incorporated into bootctl/systemd-boot.

bootctl install

Next, we need the PARTUUID of the /root partition in order to add it to our bootloader configuration.
Do this by typing:

blkid -s PARTUUID -o value /dev/sdxY

Where ‘x’ is the device letter and ‘Y’ is the partition number for the root partition. In our case it was sda1
Write the id down that it spits out, you’ll have to type it in the next part.
Now you will need to manually create a configuration file to add an entry for Arch Linux to the gummiboot manager:

nano /boot/loader/entries/arch.conf

Type the following, make sure sdaX is your root partition (mine is sda3):

title Arch Linux
linux /vmlinuz-linux
initrd /initramfs-linux.img
options root=PARTUUID=the-id-you-just-copied rw

save and exit.
NOTE: Intel processors

Processor manufacturers release stability and security updates to the processor microcode. While microcode can be updated through the BIOS, the Linux kernel is also able to apply these updates during boot. These updates provide bug fixes that can be critical to the stability of your system. Without these updates, you
may experience spurious crashes or unexpected system halts that can be difficult to track down.

Users of CPUs belonging to the Intel Haswell and Broadwell processor families in particular must install these microcode updates to ensure system stability. But all Intel users should install the updates as a matter of course.

For AMD processors the microcode updates are available in linux-firmware, which is installed as part of the base system. No further action is needed for AMD users.

Since I have an Intel i7 4770k, which is a Haswell processor, we need this installed:

pacman -S intel-ucode

then we will have to update our gummiboot by adding another initrd line for intel-ucode as follows:

initrd /intel-ucode.img
initrd /initramfs-linux.img
Now before we exit this, we are also going to set up our graphics drivers BEFORE we boot into the system. Reason being Arch’s kernel is set to use nouveau drivers by default for nvidia cards, and some cards don’t work properly and will cause a freeze/hang (such as my gtx 980 ti..)

I assume you know which GPU you are using. Arch wiki has done a great job at documenting which drivers you need to install for your hardware.
I have an Nvidia GTX 980 TI, so my latest drivers will just be nvidia. I also want the multilib drivers, so I will install lib32-nvidia-libgl:

sudo pacman -S nvidia nvidia-libgl lib32-nvidia-libgl lib32-nvidia-utils
Now you should be able to reboot into your system without the USB stick!
Type the following commands and then remove the USB stick:

exit
umount -R /mnt
reboot
——————————-

***PART 3:Making it user friendly and adding a desktop environment***
-Enabling internet connection

Now that we’ve rebooted, lets get our internet to stay on, and install an interface
first lets see what network adapters were working with via

ip link

Ignore the one listed as lo, that is loopback and is always listed.
mine was listed as
enp5s0
so we’re going to enable it via systemctl

sudo systemctl enable dhcpcd@enp5s0.service

reboot
-Installing touchpad support
If you are on a laptop and need touchpad support also type

sudo pacman -S xf86-input-synaptics

-Installing 3D support
now we add 3d support

sudo pacman -S mesa

-Installing X server display manager
now install X, which is our display manager

sudo pacman -S xorg-server xorg-server-utils xorg-xinit xorg-twm xorg-xclock xterm
-Installing a desktop manager
Let’s give ourselves an actual interface to log in to, so we will finally feel at home with our new Arch install

sudo pacman -S gnome gnome-extra
sudo pacman -S gdm
sudo systemctl enable gdm.service
sudo pacman -S gnome-tweak-tool
yaourt -S gnome-software
DONE! ENJOY YOUR NEW ARCH LINUX SYSTEM! I HOPE THIS GUIDE HELPED!!!
Feel free to subscribe to my youtube channel for more linux tutorials and plenty of other stuff!
youtube.com/gloriouseggrolltv

References:
http://serverfault.com/questions/5841/how-much-swap-space-on-a-high-memory-system
http://askubuntu.com/a/49130
http://www.tomshardware.com/faq/id-1860905/install-arch-linux-uefi.html
http://www.linuxveda.com/2014/06/07/arch-linux-tutorial/
https://wiki.archlinux.org/


