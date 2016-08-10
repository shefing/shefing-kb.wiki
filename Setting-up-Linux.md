Linux is a great OS for developer, as MacOS and any UNIX flavor. Just avoid developing on Windows, at least when we have choice, since it's more complicated, less creative, less open etc.. Use Windows to develop with .NET and alike...

## Linux OS setup

### Distro selection
I've selected [MINT](https://www.linuxmint.com/) since it appear to be a great distro these days, based on Ubuntu I've used for years and that is known to have elegant UI that is close to Windows. Also the most recent Cinammon flavor of MINT. Additionnally they code named their most recent version [Sarah](http://blog.linuxmint.com/?p=3051).

we tried to install the [MINT](https://www.linuxmint.com/) but we encountered severe bugs at installation time, that destroyed the initial windows boot capacity on Sarah computer, so we switched over to Ubuntu.

### Installation

* Backup your Windows 10 operating system (optional but highly recommended)
* Open the Disk management (right click on the start menu) 
Shrink the Windows 10 partition to make space for Ubuntu
If you have more then one unallocated partition:
Download [easeUS] (http://www.easeus.com/partition-manager/epm-free.html)
If the unallocated partitions are not adjacent:
* Select partition 1 and choose “Move/Resize Partition” to change the position of partition I and one of the unallocated spaces.
* Drag the partition handle to the left or right to combine the 2 unallocated spaces. Then, click “OK” to go back to the main interface again.
When you finish with all the partitions click "Apply".  
* Download the ISO from the [Ubuntu](http://www.ubuntu.com/download/desktop)
* Setup a bootable USB drive. This was the most tricky part. I've used [Universal USB Installer](http://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/) and I had to first reformat my drive to NTFS, the extended FAT was failing the bootable enablement.
* Once having Ubuntu CD ready as bootable on my drive I just restarted the PC,
when the screen is black, click fn+f2 (Depending on the type of computer) then go to boot and set the usb-drive to be the first in the priority order.
then click fn+10.
and run the Ubuntu installer, before going to lunch...

## Initial setups

    sudo apt-get update #to update the OS to the current.
    sudo apt-get install zsh # To install ZSH
    chsh -s /bin/zsh # To change default zsh
    wget --no-check-certificate http://install.ohmyz.sh -O - | sh # to install Oh my Zshell
    # Download Chrome from firefox browser and make it default
    sudo apt-get install guake # seems to be a better terminal than the default one

 ## Git, Ruby on rails and Heroku

### Git
    sudo apt-get install git-core git # to install git 

### Heroku toolbelt

    sudo apt-get install heroku # to install [Heroku toolbelt](https://toolbelt.heroku.com/)
    heroku # Initialize Heroku, enter credentials

### Ruby on rails
Ruby people claim that we shall not use Linux package to install Ruby since it will end up into an old package but rather use [Ruby Version Manager - RVM](rvm.io).

So it get there and run:

    gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    \curl -sSL https://get.rvm.io | bash -s stable
    \curl -sSL https://get.rvm.io | bash -s stable --rails


