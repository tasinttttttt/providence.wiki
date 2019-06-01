
# Installing providence for localhost using Vagrant

### Prerequisites:
- Download and install Virtualbox [link](https://www.virtualbox.org/wiki/Downloads)
- Download and install Vagrant [link](https://www.vagrantup.com/)

On Windows (10):
- Search bar > Control Panel > Programs and Features > Turn Windows Features On or Off
- Turn on Hyper-V
- If option does not exists / is not enabled
	- restart computer, go to bios
	- advanced options or something
	- turn on Intel Virtualization Technology
	- save changes
 
### Installation
- Clone / Download the git repository 
- Open terminal / command prompt go to the folder (easy way: type `cd ` in the terminal then drag the folder into the terminal, push enter)
- Type `vagrant up`
- It will take a while
- Browse to `localhost:8080/install`
- Follow the instructions
- Select an installation profile (ex. for art, ) [List here](https://docs.collectiveaccess.org/wiki/Metadata_Standards)
- That should be it
- Wait for the installation to complete, a message will give you the access codes.