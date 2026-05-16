# Install VirtualBox on Ubuntu 24.04 LTS
## Step 1: Import VirtualBox’s Repo GPG Key
First, we’ll import the GPG key from the VirtualBox repository to ensure the authenticity of the software we install from it.
```
wget -O- https://www.virtualbox.org/download/oracle_vbox_2016.asc | sudo gpg --dearmor --yes --output /usr/share/keyrings/oracle-virtualbox-2016.gpg
```
<img width="989" height="397" alt="vbubuntu1" src="https://github.com/user-attachments/assets/4bfa4299-2034-4243-9555-2766232f4b42" />

## Step 2: Add VirtualBox Repository
Next, we’ll add the official VirtualBox repository to our Ubuntu 22.04 system. If a new version is released, the update package will be made available with the rest of your system’s regular updates.
```
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/oracle-virtualbox-2016.gpg] http://download.virtualbox.org/virtualbox/debian $(. /etc/os-release && echo "$VERSION_CODENAME") contrib" | sudo tee /etc/apt/sources.list.d/virtualbox.list
```
<img width="1007" height="169" alt="vbubuntu2" src="https://github.com/user-attachments/assets/bc884b87-5523-4b8f-9d16-f8b309334cf1" />

## Step 3: Run System Update
Before we proceed with VirtualBox installation on our Ubuntu 24.04 system, we should refresh the list of available packages. Run the command below to update the APT repositories index.
```
sudo apt update
```
<img width="1007" height="370" alt="vbubuntu3" src="https://github.com/user-attachments/assets/fecba8bb-72c6-46ad-ad73-a558bde89d03" />

## Step 4: Install VirtualBox 7.2 on Ubuntu 24.04 LTS
We’re all set to install VirtualBox on our Ubuntu 24.04 system. Run the following commands:
```
sudo apt install virtualbox-7.2
```
<img width="991" height="543" alt="vbubuntu4" src="https://github.com/user-attachments/assets/ac05cbbb-4477-4c6b-8dad-6b3a29dca681" />

Hit “Enter” and wait for the installation to complete. Congratulations, we are done! But hold on before you run it—we have a few small but important things to take care of first.

# Install VirtualBox Extension Pack
This is an optional step, but I strongly encourage it because it will make working with VirtualBox on your Ubuntu system easier and more convenient. VirtualBox Extension Pack unlocks many great features, such as:
* USB 2 and USB 3 support
* VirtualBox Remote Desktop Protocol (VRDP)
* Host webcam passthrough
* Disk image encryption with the AES algorithm
* Intel PXE boot ROM
* Support for NVMe SSDs

Let’s highlight one peculiarity here. The Extension Pack’s version is strongly recommended to match the VirtualBox’s installed version. To verify the exact one of the just-installed VirtualBox, you can use a built-in `vboxmanage` command:
```
vboxmanage -v | cut -dr -f1
```
<img width="886" height="95" alt="vbubuntu5" src="https://github.com/user-attachments/assets/fe138d8d-fa68-4484-8c4d-caec4364b95f" />

As you can see, the installed version of VirtualBox is “7.2.2.” Therefore, you must then download the Extension Pack with the same version. So, use the below [wget command](https://linuxiac.com/wget-command-examples/) to download the appropriate Extension Pack for VirtualBox.

However, if your installation’s version is different, replace both places containing “7.2.2” in the command below with the appropriate version. You can also visit the [downloads page](https://web.archive.org/web/20260304134050/https://download.virtualbox.org/virtualbox/) and look at the available versions.
```
wget https://download.virtualbox.org/virtualbox/7.2.2/Oracle_VirtualBox_Extension_Pack-7.2.2.vbox-extpack
```
Next, to install the VirtualBox Extension pack, run the `vboxmanage` command as follows:
```
sudo vboxmanage extpack install Oracle_VirtualBox_Extension_Pack-7.2.2.vbox-extpack
```
You will be prompted to agree to Oracle’s license terms and conditions. To confirm, type “y” and press “Enter.”
<img width="886" height="412" alt="vbubuntu6" src="https://github.com/user-attachments/assets/5248f6c9-033b-4cc3-8675-73a11b372a22" />

Additionally, you can verify the installed VirtualBox extension pack version by running the following:
```
vboxmanage list extpacks
```
<img width="1000" height="342" alt="vbubuntu7" src="https://github.com/user-attachments/assets/6a6ea130-5a0a-413d-b9a8-a277f9ee360e" />

# Add User to vboxusers Group
Before using VirtualBox, [add your user account](https://linuxiac.com/add-user-to-group-linux/) to the “vboxusers” group. This is quick and simple to accomplish by running:
```
sudo usermod -aG vboxusers $USER
```
Now, perform a reboot. After login, check that you are in the “vboxusers” group with this command:
```
groups $USER
```
<img width="877" height="120" alt="vbubuntu8" src="https://github.com/user-attachments/assets/d1e1e5c9-3313-423f-9a97-bab1290cf0ef" />

# How to Uninstall VirtualBox
If you want to uninstall VirtualBox from your Ubuntu system for some reason, you can easily do so by running the command below.
```
sudo apt purge VirtualBox-7.2
```
Then, additionally, you can also “clean” your system from unnecessary package dependencies and finally remove the VirtualBox repository itself from the list of available ones.
```
sudo apt autoremove
sudo rm /etc/apt/sources.list.d/virtualbox.list
```

---

Source: https://linuxiac.com/how-to-install-virtualbox-on-ubuntu-24-04-lts/ or via Web Archive https://web.archive.org/web/20260304134050/https://linuxiac.com/how-to-install-virtualbox-on-ubuntu-24-04-lts/