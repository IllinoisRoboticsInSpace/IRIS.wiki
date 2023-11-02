# Getting Access and Creating Account
1. Ask one of the autonomous team leads to help you setup an account.
2. Install Microsoft Remote Desktop ([Mac](https://apps.apple.com/us/app/microsoft-remote-desktop/id1295203466?mt=12)) or ([Windows](https://apps.microsoft.com/detail/microsoft-remote-desktop/9WZDNCRFJ3PS?hl=en-us&gl=US))
3. Configure your username and password. Put in the hostname/ip of the desktop to connect to.

# Available Desktops on IllinoisNet:
* Dell Desktop: (irisdesktop.ece.illinois.edu)
> * Must connect to [UIUC cisco vpn](https://answers.uillinois.edu/illinois/page.php?id=98773) to access from off campus.

# Available Desktops on WIFI SSID "IRIS-UIUC":
* iris-desktop-1: (192.168.1.146)

# Add New User ([link](https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-ubuntu-20-04))
Command to add user:
```bash
sudo adduser <newusername>
```
Give sudo privileges:
```bash
sudo usermod -aG sudo <newusername>
```
Delete user (and home directory)
```bash
sudo deluser --remove-home <username>
```