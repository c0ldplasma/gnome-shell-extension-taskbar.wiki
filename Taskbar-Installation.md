## TaskBar Installation
    
### Installation Paths    
    
##### There are two possible file system paths where GNOME Shell Extensions can be installed, one path for the local user and one path for systemwide use. Please make sure to only use one of the paths for TaskBar 2020. The TaskBar folder must be named **TaskBar@c0ldplasma** , this is case-sensitive.    
    
_For the local user_:    
$HOME/.local/share/gnome-shell/extensions/**TaskBar@c0ldplasma/**    
    
_Or Systemwide_:    
/usr/share/gnome-shell/extensions/**TaskBar@c0ldplasma/**    
    
***    
    
### Tree    
    
**TaskBar@c0ldplasma/**    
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
##### Install TaskBar Version 58    
This installs TaskBar for the local user.    
Make sure that the "GNOME Shell Integration" plugin (gnome-shell-browser-plugin) is installed and enabled in your browser preferences.    
Visit [https://extensions.gnome.org/extension/2506/taskbar-updated/](https://extensions.gnome.org/extension/2506/taskbar-updated/) and click the On/Off button on the top right side to install TaskBar 2020. Once installed you can use the On/Off button to enable/disable TaskBar 2020.    
    
##### Uninstall    
Visit [https://extensions.gnome.org/local/](https://extensions.gnome.org/local/) to see your installed extensions. Click the red uninstall (X) button next to TaskBar.    
    
[Top](#taskbar-installation)    
***    
    
### [GNOME Shell Extensions Alternative](https://extensions.gnome.org/extension/2506/taskbar-updated/)    
##### Install TaskBar Version 57    
1. Download the TaskBar zip file from [https://extensions.gnome.org/extension-data/TaskBarc0ldplasma.v1.shell-extension.zip](https://extensions.gnome.org/extension-data/TaskBarc0ldplasma.v1.shell-extension.zip)
_[Terminal](https://help.ubuntu.com/community/UsingTheTerminal)_:    
`wget -O /tmp/taskbar.zip "https://extensions.gnome.org/extension-data/TaskBarc0ldplasma.v1.shell-extension.zip"`    

2. Extract the zip file to the new folder TaskBar@zpydr in the extensions directory.    
_Terminal_:    
`mkdir -p "$HOME/.local/share/gnome-shell/extensions/TaskBar@c0ldplasma/"`    
`unzip /tmp/taskbar.zip -d "$HOME/.local/share/gnome-shell/extensions/TaskBar@c0ldplasma/"`    
_Or for systemwide use_:    
`sudo mkdir -p /usr/share/gnome-shell/extensions/TaskBar@c0ldplasma/`    
`sudo unzip /tmp/taskbar.zip -d /usr/share/gnome-shell/extensions/TaskBar@c0ldplasma/`    
    
3. Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
4. Enable TaskBar 2020 on the extension website [https://extensions.gnome.org/extension/2506/taskbar-updated/](https://extensions.gnome.org/extension/2506/taskbar-updated/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool/) (Advanced Settings),    
_or via Terminal_:    
_List the enabled extensions_.    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_.    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@c0ldplasma']"`    
    
##### Uninstall    
_Terminal_:    
`rm -r "$HOME/.local/share/gnome-shell/extensions/TaskBar@c0ldplasma/"`    
_Or systemwide_:   
`sudo rm -r /usr/share/gnome-shell/extensions/TaskBar@c0ldplasma/`    
    
Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
[Top](#taskbar-installation)    
***    
    
### [GitHub](https://github.com/c0ldplasma/gnome-shell-extension-taskbar/)    
##### Install TaskBar 2020 Version 58 + New commits    
1. Clone the repository once with [git](https://help.github.com/articles/fork-a-repo/).    
_[Terminal](https://help.ubuntu.com/community/UsingTheTerminal)_:    
`git clone https://github.com/c0ldplasma/gnome-shell-extension-taskbar.git "$HOME/.local/share/gnome-shell/extensions/TaskBar@c0ldplasma/"`    
_Or for systemwide use_:    
`sudo git clone https://github.com/c0ldplasma/gnome-shell-extension-taskbar.git /usr/share/gnome-shell/extensions/TaskBar@c0ldplasma/`    
    
2. Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
3. Enable TaskBar on the extension website [https://extensions.gnome.org/extension/2506/taskbar-updated/](https://extensions.gnome.org/extension/2506/taskbar-updated/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool/) (Advanced Settings),    
_or via Terminal_:    
_List the enabled extensions_.    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_.    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@c0ldplasma']"`    
    
##### Update    
_Terminal_:    
`git --git-dir="$HOME/.local/share/gnome-shell/extensions/TaskBar@c0ldplasma/.git" --work-tree="$HOME/.local/share/gnome-shell/extensions/TaskBar@c0ldplasma/" pull`    
_Or systemwide_:    
`sudo git --git-dir=/usr/share/gnome-shell/extensions/TaskBar@c0ldplasma/.git --work-tree=/usr/share/gnome-shell/extensions/TaskBar@c0ldplasma/ pull`    

##### Uninstall    
_Terminal_:    
`rm -r "$HOME/.local/share/gnome-shell/extensions/TaskBar@c0ldplasma/"`    
_Or systemwide_:   
`sudo rm -r /usr/share/gnome-shell/extensions/TaskBar@c0ldplasma/`    
    
Restart GNOME Shell:    
X11: [ Alt ]-[ F2 ] + [ r ],    
Wayland: Make sure to save your work, then log out and log back in.    
    
[Top](#taskbar-installation)    
***    