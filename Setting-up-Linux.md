Linux is a great OS for developer, as MacOS and other UNIX flavors. So we have selected Linux or MacOS as dev platforms, and we just avoid developing on Windows, at least when we have choice, since it's more complicated, less creative, less open etc.

# Linux OS download & installation side-by-side with Windows
if Linux is installed with 19.04 or higher, skip this section!

### Distro selection
I've selected [Ubuntu](https://www.ubuntu.com/) that is one of the most popular Linux distro for desktops. I am open to changes if someone has a proposition. I've created a bootable usb disk that contains [Ubuntu Desktop 18.04](https://www.ubuntu.com/download/desktop/thank-you?version=18.04.1&architecture=amd64) and created from Windows using [Rufus](https://rufus.akeo.ie/) a bootable usb disk that is available for everyone. 

### Preparation of the computer: Boot mode
Usually we are receiving a new computer with Windows installed on it, [Lenovo ideapad 330](https://www.lenovo.com/il/en/laptops/ideapad/300-series/Ideapad-330-15-Intel/p/88IP3000996) these days. It will come with a Windows boot [UEFI]![UEFI settings from Windows 10](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface). To not lose the Windows boot and to install Ubuntu with it it is essential to boot the USB disk in UEFI mode, so Ubuntu installer will detect it. If Ubuntu installer won't detect it, then we won't have a dual boot but rather a only windows or only linux machine. 
![UEFI windows 10 settings](https://slack-files.com/T0VNSF68H-FD9ALCYLA-a61a2a631c)
- Boot the new computers (Windows only for now)
- Select Restart with Shift key pressed and go via `Troubleshotting` | 'Advanced options' to `UEFI Firmware Settings' (ot reboot while pushing F2 key for a long time) to enter the Firmware (aka Bios) screens. 
- Validate Boot mode is UEFI (not legacy), Fast boot is disabled, USB Boot is enabled.
- Ensure the Generic flash disk is first in the EFI list
- Exit and save changes, and ensure the USB stick with Ubuntu is plugged. 
- You should boot to the USB stick that will display a menu, Select `Install Ubuntu`

### Installation
There is a bug on Linux 18.04 with the Lenovo ideapad 330 mouse pad,  so at this stage the best is to connect to usb mouse.

Once you've reboot from the USB, you shall go through the installer wizard
- Select the languages and the wifi network
- Select the Normal installation and the Install 3rd parties (proprietary software) 
- Select `Install Ubuntu alongside with Windows Boot Manager`, if you do not have this option and have only `Erase disk and install Ubuntu`, it is sign the USB installer did not boot via UEFI. In such a case you need to return to Firmware since the USB booted in legacy mode
- Drag the drive space to reduce Windows and increase Ubuntu (50 G for Windows, 200 for Ubuntu)
- You're almost done, select Jerusalem Time zone
- Enter `Shefing social trust` user, and a computer name like `saryk-ideapad330`. user shefing, password Shefing2017
- Wait for a while...

### Fix the mouse pad bug by upgrading the kernel
This is most easily done using [UKUU](https://www.omgubuntu.co.uk/2017/02/ukuu-easy-way-to-install-mainline-kernel-ubuntu): 
- Add UKUU as a repo to the system: `sudo add-apt-repository ppa:teejee2008/ppa`
- Install UKUU:  `sudo apt-get install ukuu`
- run it: `sudo ukuu --install-latest`
You should be done in few minutes, if no error, reboot and remove usb mouse. 

## Upgrade to Ubuntu 18.10
See https://www.linuxbabe.com/ubuntu/upgrade-ubuntu-18-04-to-ubuntu-18-10

# Initial setups
    set hostname to something like user_brand `sudo hostnamectl set-hostname naomi_asus`
    sudo apt-get update
    sudo apt-get install git-core git # to install git 
    sudo apt-get update #to update the OS to the current.
    sudo apt-get install zsh # To install ZSH
    chsh -s /bin/zsh # To change default zsh - it requires a reboot!!
    sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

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


