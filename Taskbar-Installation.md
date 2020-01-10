## TaskBar Installation
    
### Installation Paths    
    
##### There are two possible file system paths where GNOME Shell Extensions can be installed, one path for the local user and one path for systemwide use. Please make sure to only use one of the paths for TaskBar. The TaskBar folder must be named **TaskBar@zpydr** , this is case-sensitive.    
    
_For the local user_:    
$HOME/.local/share/gnome-shell/extensions/**TaskBar@zpydr/**    
    
_Or Systemwide_:    
/usr/share/gnome-shell/extensions/**TaskBar@zpydr/**    
    
***    
    
### Tree    
    
**TaskBar@zpydr/**    
├── images/    
├── locale/    
├── schemas/    
├── scripts/    
├── extension.js    
├── lib.js    
├── LICENSE    
├── metadata.json    
├── prefs.js    
├── README    
├── README.md    
├── stylesheet.css    
├── TaskBar.pot    
└── windows.js    
         
***    
    
### Installation Sources    
    
[GNOME Shell Extensions](#gnome-shell-extensions)    
[GNOME Shell Extensions Alternative](#gnome-shell-extensions-alternative)    
[GitHub](#github)    
[Savannah](#savannah)        
[Arch Linux User Repository (AUR)](#arch-linux-user-repository-aur)    
[Debian / Ubuntu Launchpad PPA](#debian--ubuntu-launchpad-ppa)    
[SourceForge](#sourceforge)    
***    
    
### [GNOME Shell Extensions](https://extensions.gnome.org/extension/584/taskbar/)    
##### Install TaskBar Version 56    
This installs TaskBar for the local user.    
Make sure that the "GNOME Shell Integration" plugin (gnome-shell-browser-plugin) is installed and enabled in your browser preferences.    
Visit [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) and click the On/Off button on the top right side to install TaskBar. Once installed you can use the On/Off button to enable/disable TaskBar.    
    
##### Uninstall    
Visit [https://extensions.gnome.org/local/](https://extensions.gnome.org/local/) to see your installed extensions. Click the red uninstall (X) button next to TaskBar.    
    
[Top](#taskbar-installation)    
***    
    
### [GNOME Shell Extensions Alternative](https://extensions.gnome.org/extension/584/taskbar/)    
##### Install TaskBar Version 57    
1. Download the TaskBar zip file from [https://extensions.gnome.org/review/download/8043.shell-extension.zip](https://extensions.gnome.org/review/download/8043.shell-extension.zip) or [https://extensions.gnome.org/download-extension/taskbar@zpydr.shell-extension.zip?version_tag=8043](https://extensions.gnome.org/download-extension/taskbar@zpydr.shell-extension.zip?version_tag=8043).   
_[Terminal](https://help.ubuntu.com/community/UsingTheTerminal)_:    
`wget -O /tmp/taskbar.zip "https://extensions.gnome.org/review/download/8043.shell-extension.zip"`    

2. Extract the zip file to the new folder TaskBar@zpydr in the extensions directory.    
_Terminal_:    
`mkdir -p "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/"`    
`unzip /tmp/taskbar.zip -d "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/"`    
_Or for systemwide use_:    
`sudo mkdir -p /usr/share/gnome-shell/extensions/TaskBar@zpydr/`    
`sudo unzip /tmp/taskbar.zip -d /usr/share/gnome-shell/extensions/TaskBar@zpydr/`    
    
3. Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
4. Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool/) (Advanced Settings),    
_or via Terminal_:    
_List the enabled extensions_.    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_.    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@zpydr']"`    
    
##### Uninstall    
_Terminal_:    
`rm -r "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/"`    
_Or systemwide_:   
`sudo rm -r /usr/share/gnome-shell/extensions/TaskBar@zpydr/`    
    
Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
[Top](#taskbar-installation)    
***    
    
### [GitHub](https://github.com/zpydr/gnome-shell-extension-taskbar/)    
##### Install TaskBar Version 57 + New commits    
1. Clone the repository once with [git](https://help.github.com/articles/fork-a-repo/).    
_[Terminal](https://help.ubuntu.com/community/UsingTheTerminal)_:    
`git clone https://github.com/zpydr/gnome-shell-extension-taskbar.git "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/"`    
_Or for systemwide use_:    
`sudo git clone https://github.com/zpydr/gnome-shell-extension-taskbar.git /usr/share/gnome-shell/extensions/TaskBar@zpydr/`    
    
2. Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
3. Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool/) (Advanced Settings),    
_or via Terminal_:    
_List the enabled extensions_.    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_.    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@zpydr']"`    
    
##### Update    
_Terminal_:    
`git --git-dir="$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/.git" --work-tree="$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/" pull`    
_Or systemwide_:    
`sudo git --git-dir=/usr/share/gnome-shell/extensions/TaskBar@zpydr/.git --work-tree=/usr/share/gnome-shell/extensions/TaskBar@zpydr/ pull`    

##### Uninstall    
_Terminal_:    
`rm -r "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/"`    
_Or systemwide_:   
`sudo rm -r /usr/share/gnome-shell/extensions/TaskBar@zpydr/`    
    
Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
[Top](#taskbar-installation)    
***    
        
### [Savannah](https://savannah.nongnu.org/projects/taskbar/)    
##### Install TaskBar Version 57    
1. Clone the repository once with [git](https://savannah.nongnu.org/git/?group=taskbar).    
_[Terminal](https://help.ubuntu.com/community/UsingTheTerminal)_:    
`git clone https://git.savannah.nongnu.org/git/taskbar.git "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/"`    
_Or for systemwide use_:    
`sudo git clone https://git.savannah.nongnu.org/git/taskbar.git /usr/share/gnome-shell/extensions/TaskBar@zpydr/`    
    
2. Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
3. Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool/) (Advanced Settings),    
_or via Terminal_:    
_List the enabled extensions_.    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_.    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@zpydr']"`    
    
##### Update    
_Terminal_:    
`git --git-dir="$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/.git" --work-tree="$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/" pull`    
_Or systemwide_:    
`sudo git --git-dir=/usr/share/gnome-shell/extensions/TaskBar@zpydr/.git --work-tree=/usr/share/gnome-shell/extensions/TaskBar@zpydr/ pull`    

##### Uninstall    
_Terminal_:    
`rm -r "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/"`    
_Or systemwide_:   
`sudo rm -r /usr/share/gnome-shell/extensions/TaskBar@zpydr/`    
    
Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
[Top](#taskbar-installation)    
***    
    
### [Arch Linux User Repository (AUR)](https://aur.archlinux.org/packages/gnome-shell-extension-taskbar/)     
##### Install TaskBar Version 57    
1. Either use [yaourt](https://archlinux.fr/yaourt-en),     
_Terminal_:    
`yaourt -Sa gnome-shell-extension-taskbar`    
or clone with [git](https://wiki.archlinux.org/index.php/Git) and build TaskBar from the [AUR](https://wiki.archlinux.org/index.php/AUR).    
_Terminal_:    
`git clone https://aur.archlinux.org/gnome-shell-extension-taskbar.git "$HOME/builds/gnome-shell-extension-taskbar/"`     
`cd "$HOME/builds/gnome-shell-extension-taskbar/" && makepkg -s`    
`sudo pacman -U gnome-shell-extension-taskbar-*-any.pkg.tar.xz`    
`rm "$HOME/builds/taskbar.tar.gz"`
    
2. Restart GNOME Shell.    
    
3. Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool/) (Advanced Settings),    
_or via Terminal_:    
_List the enabled extensions_.    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_.    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@zpydr']"`    
    
##### Update    
With [yaourt](https://archlinux.fr/yaourt-en) you can update your system including [AUR packages](https://aur.archlinux.org/packages/).    
_Terminal_:    
`yaourt -Syua`    
_Or:_          
`sudo git --git-dir=/usr/share/gnome-shell/extensions/TaskBar@zpydr/.git --work-tree=/usr/share/gnome-shell/extensions/TaskBar@zpydr/ pull`           
and restart GNOME Shell.          
                      
##### Uninstall      
_Terminal_:       
`yaourt -Rs gnome-shell-extension-taskbar`   
`rm -rf "$HOME/builds/gnome-shell-extension-taskbar/"`    
_Or_:    
`sudo pacman -Rs gnome-shell-extension-taskbar`    
`rm -rf "$HOME/builds/gnome-shell-extension-taskbar/"`    
    
Restart GNOME Shell.    
    
[Top](#taskbar-installation)    
***    
    
### [Debian / Ubuntu Launchpad PPA](https://launchpad.net/~zpydr/+archive/gnome-shell-extension-taskbar/)     
##### Install TaskBar Version 57     
     
Starting with Debian Stretch (9) and Ubuntu Yakkety (16.10), TaskBar can be installed without adding a repository. This might not be the latest available version.     
_[Terminal](https://help.ubuntu.com/community/UsingTheTerminal)_:    
`sudo apt install gnome-shell-extension-taskbar`    
         
         
To add the Launchpad PPA Repository:     
     
0. Debian Jessy: Install the software-properties-common package.     
_Terminal_:    
`sudo apt install software-properties-common`    

1. Add the repository.    
_[Terminal](https://help.ubuntu.com/community/UsingTheTerminal)_:    
`sudo add-apt-repository ppa:zpydr/gnome-shell-extension-taskbar`    

2. Debian: Edit the sources list file (Example: Debian Wheezy).    
_Terminal_:    
`sudo gedit /etc/apt/sources.list.d/zpydr-gnome-shell-extension-taskbar-wheezy.list`    
In deb and deb-src: Replace "trusty" with the Debian release code name: wheezy.    
Save and exit.    
    
3. Update the sources list and install.    
_Terminal_:    
`sudo apt update`    
`sudo apt install gnome-shell-extension-taskbar`    
    
4. Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
5. Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool/) (Advanced Settings),    
_or via Terminal_:    
_List the enabled extensions_.    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_.    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@zpydr']"`    
    
##### Update    
Updating your system will include the Launchpad repository.    
_Terminal_:    
`sudo apt update`    
`sudo apt upgrade`    
        
##### Uninstall    
_Terminal_:    
`sudo apt remove gnome-shell-extension-taskbar`    
`sudo add-apt-repository --remove ppa:zpydr/gnome-shell-extension-taskbar`    
`sudo apt update`    
    
Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
[Top](#taskbar-installation)    
***    
    
### [SourceForge](https://sourceforge.net/projects/gnome-shell-extension-taskbar/)    
##### Install TaskBar Version 57    
1. Clone the repository once with [git](https://sourceforge.net/p/forge/documentation/Git/).    
_[Terminal](https://help.ubuntu.com/community/UsingTheTerminal)_:    
`git clone https://git.code.sf.net/p/gnome-shell-extension-taskbar/code "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/"`    
_Or for systemwide use_:    
`sudo git clone https://git.code.sf.net/p/gnome-shell-extension-taskbar/code /usr/share/gnome-shell/extensions/TaskBar@zpydr/`    
    
2. Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
3. Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool/) (Advanced Settings),    
_or via Terminal_:    
_List the enabled extensions_.    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_.    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@zpydr']"`    
    
##### Update    
_Terminal_:    
`git --git-dir="$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/.git" --work-tree="$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/" pull`    
_Or systemwide_:    
`sudo git --git-dir=/usr/share/gnome-shell/extensions/TaskBar@zpydr/.git --work-tree=/usr/share/gnome-shell/extensions/TaskBar@zpydr/ pull`    

##### Uninstall    
_Terminal_:    
`rm -r "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/"`    
_Or systemwide_:   
`sudo rm -r /usr/share/gnome-shell/extensions/TaskBar@zpydr/`    
    
Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
[Top](#taskbar-installation)    
     
