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
cd Yonah_scripts/setup
bash bone_setup.sh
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

The loaded image will begin its setup process once a user SSHs into it, this is to allow the script to receive some user input and inform the user when setup has completed. Once you SSH into the bone, it will immediately begin its setup process. It may ask for the sudo password a few times. At the end of the setup, it will ask for a phone number to set up telegram, this is the phone number that will be used by the device itself. After this, it will ask for an OTP. The OTP will be sent to the telegram account, so you will need another device with telegram authorized to receive the OTP. It will then ask for an admin number. This is the phone number used by the admin telegram account. Once this is done, you will need to use a GCS that has already been setup. Open rqt, go to full menu->change identifiers>add new air identifiers and fill in the appropriate information. Once you press ok, it will send a message to the admin account which will assign the new bone its device id and complete the setup. The bone will now print setup complete and exit the script. You can now reboot the bone to finish the setup.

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

### AWS

To set up the admin account on AWS, you will need to clone the [yonah scripts](https://github.com/yonahbox/yonah_scripts) repo, go to the `setup/aws` directory and run `systemd_setup.sh`. This will download the required files, copy them to the correct location and enable the required systemd services for the script to function properly.

# Ground Side Installation

Clone the [yonah scripts](https://github.com/yonahbox/yonah_scripts) repo and go to the `setup` directory. run the `gcs_setup.sh` script. This script will install all the required packages and build telegram. At the end of the setup, it will ask for a phone number, this is the phone number that will be used by the GCS. It will the ask for an OTP sent to telegram. After this, it will ask for the admin phone number. This is the phone number used by the admin account. The script will pause after this is given and you will need another authorized GCS. In the authorized GCS, you will need to go to full menu>change identifiers>add new ground identifier and provide the required information. Once you click ok, it will send a message to admin which will set the device id for the ground device. The setup script on the ground device should have exited now and you can restart the GCS to complete the setup

# Server Side Installation