## TaskBar Settings      
      
[Overview Tab](#taskbar-settings-overview-tab)      
[Panels Tab](#taskbar-settings-panels-tab)      
[Tasks (I) Tab](#taskbar-settings-tasks-i-tab)      
[Tasks (II) Tab](#taskbar-settings-tasks-ii-tab)      
[Tasks (III) Tab](#taskbar-settings-tasks-iii-tab)      
[Buttons Tab](#taskbar-settings-buttons-tab)      
[Separators Tab](#taskbar-settings-separators-tab)      
[Preview Tab](#taskbar-settings-preview-tab)      
[Misc Tab](#taskbar-settings-misc-tab)      
      
***      
      
**Please restart GNOME Shell after making extensive changes to the TaskBar settings:**      
X11: [ Alt ]-[ F2 ] + [ r ].      
Wayland: Make sure to save your work, then log out and log back in.      
      
***      
      
**Access the TaskBar Settings window:**      
Right-click the TaskBar Desktop Button ![](https://github.com/c0ldplasma/gnome-shell-extension-taskbar/blob/master/images/desktop-button-default.png) (This can be turned on/off at the Buttons Tab).      
      
**or** Open a [Terminal](https://help.ubuntu.com/community/UsingTheTerminal) and paste:      
`gnome-shell-extension-prefs TaskBar@c0ldplasma`      
      
**or** Open [GNOME Tweak Tool](https://wiki.gnome.org/Apps/GnomeTweakTool/) (Advanced Settings), click on Extensions in the sidebar and then click the gearwheel button next to TaskBar. gnome-tweak-tool might not be pre-installed on your OS.      
      
**or** Visit [TaskBar at the GNOME Shell Extensions Website](https://extensions.gnome.org/extension/584/taskbar/) and click the tools button next to the ON/OFF button at the top-right. This is also available at your [Installed Extensions](https://extensions.gnome.org/local/) website. Make sure that the "GNOME Shell Integration" plugin (gnome-shell-browser-plugin) is installed and enabled in your browser preferences.      
      
***      
      
**Export and Import all Settings** at the About Tab. This will run shell commands:    
Export:        
`dconf dump /org/gnome/shell/extensions/TaskBar/ >$HOME/taskbar.dconf`      
        
Import:        
`dconf load /org/gnome/shell/extensions/TaskBar/ <$HOME/taskbar.dconf`    
      
***      
      
**Reset all Settings** at the About Tab. This will run a shell command:    
`dconf reset -f /org/gnome/shell/extensions/TaskBar/`      
      
***      
      
### TaskBar Settings Overview Tab      
![TaskBar Settings Overview Tab](https://github.com/c0ldplasma/gnome-shell-extension-taskbar-content/blob/master/screenshot_overview.png)      
      
**Tasks** Default: ON      
Adds buttons, one for each window ('Task'), to the TaskBar container on the top panel.        
The buttons show icons of the respective applications.         
Clicking buttons will activate, minimize or close windows.             
A right click will open the application menu (for GNOME applications; 'Quit' only, for other applications) and when grouped by application, also show a list of grouped windows to choose from.             
When hovering, a preview including the application name, window title and a small live screen of the window will appear. This can be set at the 'Preview' tab.             
Label can be added to the icons, showing the application name or window title. There are various settings to be found at the 'Tasks (I-III)' tabs.             
      
**Desktop Button** Default: ON      
Adds a 'Desktop Button' to the TaskBar container on the top panel.          
Clicking the button will toggle the desktop view.      
A right click will open the TaskBar settings window.          
Icon and right-click option can be changed at the 'Buttons' tab.      
      
**Workspace Button** Default: ON      
Adds a 'Workspace Button' to the TaskBar container on the top panel.          
The button shows the index number of the active workspace.             
A left click will switch to the next, higher workspace.      
A right click will switch to the previous, lower workspace.      
Index format, scrolling and color can be set at the 'Buttons' tab.         
      
**Appview Button** Default: ON      
Adds an 'Appview Button' to the TaskBar container on the top panel.          
A left click will open the desktop 'Applications' view.      
A right click will open the desktop 'Overview'.      
Icon and clicking order can be set at the 'Buttons' tab.         
      
**Favorites** Default: OFF      
Adds buttons, one for each 'Favorite' application, to the TaskBar container on the top panel.        
The buttons show icons of the respective applications.         
Clicking the buttons will open the applications.      
When hovering, a preview including the application name and description will appear. This can be set at the 'Preview' tab.             
'Favorites' can be added, removed and re-ordered via the GNOME Desktop Overview and Dash.                   
      
**Align** (Tasks, Desktop Button, Workspace Button, Appview Button, Favorites)      
Choose one TaskBar component to re-order from the drop-down menu.      
Clicking '<' or '>' moves the selection to the left or right within the TaskBar container, swapping places with the other components.
      
**Top Panel** Default: ON      
Shows the top panel.      
Additional settings at the 'Panels' tab.        
      
**Bottom Panel** Default: OFF      
Removes TaskBar from the top panel and adds it to a new bottom panel.     
Additional settings at the 'Panels' tab.        
      
[Top](#taskbar-settings)      
***      
      
### TaskBar Settings Panels Tab      
![TaskBar Settings Panels Tab](https://github.com/c0ldplasma/gnome-shell-extension-taskbar-content/blob/master/screenshot_panels.png)      
      
**Align TaskBar**      
Description.      
      
**Panel Size** Default: 27 (px)      
Description.      
      
**Adjust TaskBar Icon Size** Default: 0 (px)      
Description.      
      
**Adjust TaskBar Label Size** Default: 0 (px)      
Description.      
      
**Adjust Panel Content Size** Default: 0 (px)      
Description.      
      
**Anchor Point** Default: 0 (px)      
Description.      
      
**Panel Background Color and Opacity**      
Description.      
      
[Top](#taskbar-settings)      
***      
      
### TaskBar Settings Tasks (I) Tab      
![TaskBar Settings Tasks (I) Tab](https://github.com/c0ldplasma/gnome-shell-extension-taskbar-content/blob/master/screenshot_tasks1.png)      
      
**Tasks on All Workspaces** Default: OFF      
Description.      
      
**Sort Tasks by Application** Default: OFF      
Description.      
      
**Tasks Label** Default: OFF      
Description.      
      
**Tasks Label Width** Default: 150 (px)      
Description.      
      
**Tasks Container Width** Default: 0 (Tasks)      
Description.      
      
**Space between Tasks** Default: 4 (px)      
Description.      
      
**Tasks Application Menu** Default: Right Click      
Description.      
      
**Close Tasks** Default: OFF      
Description.      
      
[Top](#taskbar-settings)      
***      
      
### TaskBar Settings Tasks (II) Tab      
![TaskBar Settings Tasks (II) Tab](https://github.com/c0ldplasma/gnome-shell-extension-taskbar-content/blob/master/screenshot_tasks2.png)      
      
**Scroll Tasks** Default: OFF      
Description.      
      
**Active Task Frame** Default: ON      
Description.      
      
**Inactive Task Frame** Default: OFF      
Description.      
      
**Activate Tasks on Hover** Default: OFF      
Description.      
      
**Hover Delay** Default: 350 (ms)      
Description.      
      
**Blink Tasks on Alert** Default: OFF      
Description.      
      
**Blink Rate** Default: 750 (ms)      
Description.      
      
**Blink Color**      
Description.      
      
[Top](#taskbar-settings)      
***      
      
### TaskBar Settings Tasks (III) Tab      
![TaskBar Settings Tasks (III) Tab](https://github.com/c0ldplasma/gnome-shell-extension-taskbar-content/blob/master/screenshot_tasks3.png)      
      
**Active Task Background Color & Opacity** Default: OFF      
Description.      
      
**Inactive Tasks Background Color & Opacity** Default: OFF      
Description.      
      
**Active Task Label Color & Opacity** Default: OFF      
Description.      
      
**Inactive Tasks Label Color & Opacity** Default: OFF      
Description.      
      
**Active Task Frame Color & Opacity** Default: OFF      
Description.      
      
**Inactive Tasks Frame Color & Opacity** Default: OFF      
Description.      
      
**Blacklist Apps** Default: OFF      
Description.      
      
[Top](#taskbar-settings)      
***      
      
### TaskBar Settings Buttons Tab      
![TaskBar Settings Buttons Tab](https://github.com/c0ldplasma/gnome-shell-extension-taskbar-content/blob/master/screenshot_buttons.png)      
      
**Desktop Button Right Click opens Preferences (this)** Default: ON      
Description.      
      
**Desktop Button Icon**      
Description.      
      
**Workspace Button Index** Default: Index      
Description.      
      
**Scroll Workspaces** Default: OFF      
Description.      
      
**Workspace Button Color** Default: OFF      
Description.      
      
**Adjust Workspace Button Width** Default: 0 (px)      
Description.      
      
**Appview Button Left & Right Click Toggle** Default: L Appview R Overview      
Description.      
      
**Appview Button Icon**      
Description.      
      
[Top](#taskbar-settings)      
***      
      
### TaskBar Settings Separators Tab      
![TaskBar Settings Separators Tab](https://github.com/c0ldplasma/gnome-shell-extension-taskbar-content/blob/master/screenshot_separators.png)      
      
**Set the width of Separators to the left and right of TaskBar. This is also available for Tasks Container, Desktop Button, Workspace Button, Appview Button and Favorites** Default: 0 (px)      
Description.      
      
[Top](#taskbar-settings)      
***      
      
### TaskBar Settings Preview Tab      
![TaskBar Settings Preview Tab](https://github.com/c0ldplasma/gnome-shell-extension-taskbar-content/blob/master/screenshot_preview.png)      
      
[Top](#taskbar-settings)      
***      
      
### TaskBar Settings Misc Tab      
![TaskBar Settings Misc Tab](https://github.com/c0ldplasma/gnome-shell-extension-taskbar-content/blob/master/screenshot_misc.png)      
      
[Top](#taskbar-settings)      
***      
      