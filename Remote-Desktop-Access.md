# Getting Access and Creating Account
1. Ask one of the autonomous team leads to help you setup an account.
2. Install Windows Remote Desktop (Mac) or Search for the Remote Desktop App (Windows)
3. Configure your username and password. Put in the name of the desktop to connect to.

# Available Desktops (Connect through WIFI SSID "IRIS-UIUC"):
* iris-desktop-1 (192.168.1.146)
* iris-desktop-2 (192.168.1.136)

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