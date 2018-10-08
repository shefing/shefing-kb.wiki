Linux is a great OS for developer, as MacOS and other UNIX flavors. So we have selected Linux or MacOS as dev platforms, and we just avoid developing on Windows, at least when we have choice, since it's more complicated, less creative, less open etc.

# Linux OS setup

### Distro selection
I've selected [Ubuntu](https://www.ubuntu.com/) that is one of the most popular Linux distro for desktops. I am open to changes if someone has a proposition. I've created a bootable usb disk that contains [Ubuntu Desktop 18.04](https://www.ubuntu.com/download/desktop/thank-you?version=18.04.1&architecture=amd64) and created from Windows using [Rufus](https://rufus.akeo.ie/) a bootable usb disk that is available for everyone. 

### Preparation of the computer
#### Boot mode
Usually we are receiving a new computer with Windows installed on it, [Lenovo ideapad 330](https://www.lenovo.com/il/en/laptops/ideapad/300-series/Ideapad-330-15-Intel/p/88IP3000996) these days. It will come with a Windows boot [UEFI]![UEFI settings from Windows 10](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface). To not lose the Windows boot and to install Ubuntu with it it is essential to boot the USB disk in UEFI mode, so Ubuntu installer will detect it. If Ubuntu installer won't detect it, then we won't have a dual boot but rather a only windows or only linux machine. 
![UEFI windows 10 settings](https://slack-files.com/T0VNSF68H-FD9ALCYLA-a61a2a631c)
- Boot the new computers (Windows only for now)
- Select Restart with Shift key pressed and go via `Troubleshotting` | 'Advanced options' to `UEFI Firmware Settings' (ot reboot while pushing F2 key for a long time) to enter the Firmware (aka Bios) screens. ![UEFI options in Windows 10](![](https://shefing.slack.com/files/U0VNMJ1TJ/FD9ALCYLA/img_20181008_145556.jpg))
- Validate Boot mode is UEFI (not legacy), Fast boot is disabled, USB Boot is enabled.
- Ensure the Generic flash disk is first in the EFI list
- Exit and save changes, and ensure the USB stick with Ubuntu is plugged. 
- You should boot to the USB stick that will display a menu, Select `Install Ubuntu`

#### Disk partitions
* Open the Disk management (right click on the start menu) 
Shrink the Windows 10 partition to make space for Ubuntu
If you have more then one unallocated partition:
Download [easeUS] (http://www.easeus.com/partition-manager/epm-free.html)
If the unallocated partitions are not adjacent:
* Select partition 1 and choose “Move/Resize Partition” to change the position of partition I and one of the unallocated spaces.
* Drag the partition handle to the left or right to combine the 2 unallocated spaces. Then, click “OK” to go back to the main interface again.

## Create the usb iso (done for you...)
When you finish with all the partitions click "Apply".  
* Download the ISO from the [Ubuntu](http://www.ubuntu.com/download/desktop)
* Setup a bootable USB drive. This was the most tricky part. I've used [Universal USB Installer](http://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/) and I had to first reformat my drive to NTFS, the extended FAT was failing the bootable enablement.
* Once having Ubuntu CD ready as bootable on my drive I just restarted the PC,
when the screen is black, click fn+f2 (Depending on the type of computer) then go to boot and set the usb-drive to be the first in the priority order.
then click fn+10.
and run the Ubuntu installer, before going to lunch...

## Initial setups

    sudo apt-get install git-core git # to install git 
    sudo apt-get update #to update the OS to the current.
    sudo apt-get install zsh # To install ZSH
    chsh -s /bin/zsh # To change default zsh
    wget --no-check-certificate http://install.ohmyz.sh -O - | sh # to install Oh my Zshell
    # Download Chrome from apt-get following https://www.howopensource.com/2011/10/install-google-chrome-in-ubuntu-11-10-11-04-10-10-10-04/
    wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add - # add Google key to the repo
    sudo sh -c 'echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list' # add the repo
    sudo apt-get update
    sudo apt-get install google-chrome-stable # or google-chrome-beta or google-chrome-unstable

## Heroku toolbelt

    sudo add-apt-repository "deb https://cli-assets.heroku.com/branches/stable/apt ./"
    sudo apt-get install software-properties-common # debian only
    sudo add-apt-repository "deb https://cli-assets.heroku.com/branches/stable/apt ./"
    curl -L https://cli-assets.heroku.com/apt/release.key | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install heroku

## Ruby on rails
Ruby people claim that we shall not use Linux package to install Ruby since it will end up into an old package but rather use [Ruby Version Manager - RVM](rvm.io).

So it get there and run:

    gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    \curl -sSL https://get.rvm.io | bash -s stable
    \curl -sSL https://get.rvm.io | bash -s stable --rails


