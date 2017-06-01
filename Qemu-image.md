#  Install Qemu on the Windows host
1. Download the latest version of the Qemu installer executable from: https://qemu.weilnetz.de/w64/
1. Execute the just downloaded installer


# Install Qemu manager on the Windows host
1. Google for: "Qemu Manager" as the original website is offline
2. Download the installer (v7.0)
3. Install Qemu Manager

# Create "Crossbuild" Virtual Machine
1. Start "Qemu Manager" 
1. Choose for "Create New VM" (plus sign)
1. Give name: "Crossbuild"
1. Select platform: Standard x86/x64 PC
1. Select operating system: Linux
1. Choose "Next"
1. Select memory size: 1024mb
1. Select: Create New Virtual Disk Image
1. Select Disk Image Size: 5000MB
1. Select Disk Image Type: Qcow2
1. Finish
1. Change "Enable Sound Card" to "no"
1. Change "CPU Type" to "64 bit"

# Install "Crossbuild" environment
1. Download a Linux iso image, for instance: Fedora Workstation
1. Place this iso image in folder: C:\Program Files (x86)\QemuManager\media
1. Select the "CDROM" and select the Linux ISO image.
1. Start the machine
1. Select to install Fedore

