# Software Installation

Installation steps required to install packages on all devices

# Air Side Installation

### Base setup

A brief overview of the installation procedure

- Set up Ubuntu 20.04 for the bone
- Update system packages and install required packages
- Clone the yonah ROS [repo](https://github.com/yonahbox/yonah_ros_packages) and set up the ROS environment
- Perform post-installation tasks

## Script Method

Follow [this](https://www.digikey.com/eewiki/display/linuxonarm/BeagleBone+Black#BeagleBoneBlack-InstallKernelandRootFileSystem) link to install Ubuntu 20.04 onto a micro SD card. Once it has been installed, clone the [yonah_scripts](https://github.com/yonahbox/yonah_scripts) repo and run the bonesetup scripts

``` 
git clone https://github.com/yonahbox/Yonah_scripts.git
cd Yonah_scripts/Bonesetup
bash 00_Bonesetup.sh
```

This will setup the bone with the required packages

## Clone Method

The first step is to flash a pre-existing image of an SD card containing Ubuntu 20.04.
This method mentioned here requires a computer running Ubuntu or any other Linux distribution with GNU/coreutils. The specific command needed is `dd`. It should be noted that this method does not always work on every computer, if this method does not work with your computers built in SD card reader, try an external SD card reader or a different computer if possible

The first step is to insert the SD card and find its device name (eg `/dev/mmcblk0`). There are multiple ways to find the device name, one method is to run `df -h` and locate the partitions that match the SD card size.

once the device name is identified, unmount any partitions that were mounted and run the following command
```
gunzip --stdout <image.img.gz> | sudo dd bs=4M of=<device name>
```

Once the process is completed, you can put the micro SD card into a beaglebone and boot it up.

Now that you have a working version of Ubuntu 20.04 running on your bone, you need to get it up to date. Once the bone boots up, connect to it via SSH and run the following commands

```
sudo apt update
sudo apt upgrade
```

It would also be a good idea to update the yonah packages as well

```
cd ~/Yonah_ROS_packages
git pull
cd ogc
catkin_make
```

You will also need to create a new RSA key and convert it to be compatible with paramiko

```
ssh-keygen -t rsa
ssh-keygen -p -m PEM -f ~/.ssh/id_rsa
```

## Post installation

### RUT955 setup
In order to communicate with the RUT955 over SSH, we need to add the bones new SSH key to the RUT955.

On the bone run
```
ssh-copy-id root@192.168.1.1
```

On the RUT955 itself, run
```
cp /root/.ssh/authorized_keys /etc/dropbear
chmod 700 /etc/dropbear
chmod 600 /etc/dropbear/authorized_keys
```

### Telegram
If you followed the cloning method, you will need to setup telegram here, the scripting method should have already completed this. In order for the bone to communicate over telegram, it has to be authenticated with a telegram account. This can be done by running a script from the `yonah_scripts` repo

```
cd ~/Yonah_scripts/Bonesetup/telegram
./tele_auth
```

The script will ask for the phone number (in the format 6512345678). Once entered, the number will receive an OTP that has to then be entered into the program.

### Syncthing

By default, syncthing only allows access to its web ui from the device itself. This can be changed by editing the `~/.config/syncthing/config.xml` file. You will need to open the file (using some text editing program like `nano` or `vim`) and change the tag in `configuration` -> `gui` -> `address` from `127.0.0.1:8384` to `0.0.0.0:8384` and restart syncthing.

Once it has started, you will be able to access the syncthing web ui at `<ip address of bone>:8384`

In the bottom right of the web ui, select `Add Remote Device`
- If you are connected to the same network as another device running syncthing, it will appear here, if not you will have to enter a device id
- Ensure that you name the device correctly (this can help with identifiying the device later on)
- In the sharing menu, select introducer and folder to share

You will now have to go to the other devices and accept the device request and folder request. This has to be done on all devices to ensure proper syncing

You may also need to restart syncthing for all the connections to occur properly

### AWS

# Ground Side Installation

# Server Side Installation