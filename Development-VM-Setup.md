# IRIS Development Environment Setup
The IRIS development environment is meant to be consistent among all collaborators as time spent configuring dependencies removes time from developing meaningful robot systems. This can be tricky as our development environment requires not only specific dependencies but also a specific operating system. Therefore it is recommended to develop in a virtual machine (vm) such that all development is isolated from the developer's host operating system so any changes to dependencies can be quickly and safely made. This is also necessary for students to keep their host operating system safe from any operating system level changes that might be done in the vm. The recommended and guaranteed way to setup your development environment is to use the preconfigured vm we provide.
## Host Operating System Options
- Windows:
  - VMWare Virtual Machine:
    1. Follow the VMWare Installation Instructions.
    2. 

# VMWare Installation Instructions:


# Preconfigured VM Setup Instructions
Preconfigured IRIS VM Credentials:
- Username: iris
- Computer name: iris-vm
- Password (The literal space character): " "

# Detailed Setup Instructions
- Provide the VM a minimum of 5GB (5120 MB) of RAM.
- 30 GB of disk storage.
- 8 processors
- Select Keyboard
- Select Minimal Installation
- Select "Erase disk and install Ubuntu"
  - Press "Install Now" and "Continue"
- Select Timezone and press "Continue"
- Set <Your name> to "iris"
- Set <Your computer's name> to "iris-vm"
- Set <Pick a username> to "iris".
- Set <Choose a password> and <Confirm your password> to " ". Literally just the space character.
- Skip "Online Accounts", Press Next on "Livepatch", Select "No, don't send system info", Press Next, Press Next on "Welcome to Ubuntu", Select Done on "Ready to go".
- If the Software Updater application opens up close it.