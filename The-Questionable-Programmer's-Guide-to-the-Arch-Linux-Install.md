On this page, you'll find my guide to installing Arch Linux. Although it uses a variety of resources, it primarily makes use of the ArchWiki Installation Guide, as seen [here](https://wiki.archlinux.org/title/installation_guide). 

Without further ado, let's begin!

# What do I Need?
* x86_64-Compatible Machine with at least 512 MiB of RAM and at least 5 GiB of memory and an onboard ethernet port. 
* Bootable USB Stick with at least 1 GiB.

That's pretty much it. Some items, such as a keyboard and display, are needed but not explicitly stated.

# Accquire an Installation Medium
1. Go to the download website and click on a mirror (I recommend `acm.wpi.edu`). 
2. In that mirror, you will see a filesystem. Find and click on the file with the extension `.iso`. It should begin downloading once clicked. 
3. Download and install [Rufus](https://rufus.ie/en/). This will allow us to prepare the USB.
4. Launch Rufus and insert your USB. It should appear like this: 
![image](https://user-images.githubusercontent.com/33737039/157519863-c1663046-7bdd-460e-8da1-08c06729ac0f.png)
5. Click "SELECT" and select the downloaded Arch ISO.
6. Click "START" when ready to begin. This process could take up to 10 minutes.

# Installation
## Check the Boot Mode
1. A very important step is to check the boot mode. Run this command on the booted computer to check its mode: `ls /sys/firmware/efi/efivars`
2. If this shows the directory without errors, then the system is booted in UEFI mode. Otherwise, the system may be booted in BIOS mode. The UEFI mode will require additional steps. Those steps will be indicated by red text!