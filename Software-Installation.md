# Software Installation

Installation steps required to install packages on all devices.

>**NOTE:** The first time setup for creating a new system with a new identifiers file is [here](#Initial-setup-of-identifiers-system)

# Air Side Installation

## Base setup

A brief overview of the installation procedure

- Set up Ubuntu 20.04 for the bone
- Update system packages and install required packages
- Clone the yonah ROS [repo](https://github.com/yonahbox/yonah_ros_packages) and set up the ROS environment
- Perform post-installation tasks

### Script Method

Follow [this](https://www.digikey.com/eewiki/display/linuxonarm/BeagleBone+Black#BeagleBoneBlack-InstallKernelandRootFileSystem) link to install Ubuntu 20.04 onto a micro SD card. Once it has been installed, clone the [yonah_scripts](https://github.com/yonahbox/yonah_scripts) repo and run the bonesetup scripts

``` 
git clone https://github.com/yonahbox/Yonah_scripts.git
cd Yonah_scripts/setup
bash bone_setup.sh
```

This will setup the bone with the required packages

### Clone Method

The first step is to flash a pre-existing image of an SD card containing Ubuntu 20.04.
This method mentioned here requires a computer running Ubuntu or any other Linux distribution with GNU/coreutils. The specific command needed is `dd`. It should be noted that this method does not always work on every computer, if this method does not work with your computers built in SD card reader, try an external SD card reader or a different computer if possible

The first step is to insert the SD card and find its device name (eg `/dev/mmcblk0`). There are multiple ways to find the device name, one method is to run `df -h` and locate the partitions that match the SD card size.

once the device name is identified, unmount any partitions that were mounted and run the following command
```
gunzip --stdout <image.img.gz> | sudo dd bs=4M of=<device name>
```

Once the process is completed, you can put the micro SD card into a beaglebone and boot it up.

The loaded image will begin its setup process once a user SSHs into it, this is to allow the script to receive some user input and inform the user when setup has completed. Once you SSH into the bone, it will immediately begin its setup process. It may ask for the sudo password a few times.

### Authentication

Near the end of the setup process, an authentication process will take place, which requires you to make a few inputs: 

* The script will ask for a phone number to set up telegram, this is the phone number that will be used by the device itself.
* After this, it will ask for an OTP. The OTP will be sent to the telegram account of the phone number you input, so you will need another device (preferably a phone, or a PC running telegram desktop/web) that already has the telegram account to receive the OTP.
* The script will then ask for an admin number. This is the phone number used by the admin server's telegram account.
* Once this is done, you will need to use a GCS that was previously authenticated by the server to verify the identity of this new device
* In the authenticated GCS, open rqt alongside the telegram link node (@TODO: Instructions on how to launch the nodes), go to **full menu->change identifiers>add new air identifiers** and fill in the appropriate information.
* Once you press ok, it will send a message to the admin account which will assign the new bone its device id and complete the setup.
* The bone will now print setup complete and exit the script. You can now reboot the bone to finish the setup.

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

# Ground Side Installation

Clone the [yonah scripts](https://github.com/yonahbox/yonah_scripts) repo and go to the `setup` directory. run the `gcs_setup.sh` script. This script will install all the required packages and build telegram.

Near the end of the setup, an authentication process will take place; the procedures to follow are similar to [here](#authentication).

After the setup, you should add the ssh keys of the GCS into the ground-bsaed RUT router. Steps are similar to [here](#RUT955-setup).

# Server Side Installation

The server should be running Ubuntu 16.04, 18.04 or 20.04. 4 main steps are required in the server setup:

1. Initial setup of systemd and other critical files
2. Data Link (Tech) script
3. Giving devices ssh access to the server
4. Setting up of Apache2 server (for OGC SBD Link)

> The setup is designed for Amazon Web Services (AWS) server. It should work on other services that also run Linux, but the installation procedures may be slightly different.

## Initial setup

To set up the admin account on the server, you will need to:
1. SSH into the server
2. Clone the [yonah scripts](https://github.com/yonahbox/yonah_scripts) repo into the server's home directory
3. Go to the `setup/aws` directory and run `server_setup.sh`.

This script will copy the Data Link (Tech), SBD and OGC service files to the correct location and enable the required systemd services for the OGC service to function properly.

After this initial setup, the system will prompt you to do further manual configurations, which are shown below.

## Data Link (Tech) script

The script for Data Link (Tech) is **socket_server.py** and it can be found in the [Yonah_scripts](https://github.com/yonahbox/Yonah_scripts/blob/master/AWS/socket_server.py) folder. This script should already have been copied to the server's home folder in the initial setup step; if not, copy it manually.

After adding the script, the next step is to set the script to autostart on server bootup. This is done using crontab (@TODO: This will eventually be deprecated in favour of systemd, so as to standardize with other components of the server)

* To edit crontab: Type crontab -e
* At the end of the file, add the following line: python3 socket_server.py <aircraft no>&
* E.g. if running Nemo 4 and 5 Data link on the server, the command will be python3 socket_server.py 4 5&
* More info can be found in this [forum post on crontab](https://askubuntu.com/questions/814/how-to-run-scripts-on-start-up).

## Giving devices ssh access to the server

Devices that communicate using the Data Link (Tech) and OGC SBD Link require ssh access to the server. The simplest way to add them is to directly add the public RSA keys of these devices to the `~/.ssh/authorized_keys` file in the server. This has to be done using a device that already has prior access to the server.

An alternate, automated method to add keys to the server is explained in this [post](https://serverfault.com/questions/201811/how-to-send-my-public-keys-to-ec2-server). However, this still requires a device with existing access to the server.

## Setting up Apache2 service

The Apache2 web hosting service is used to receive messages from Rockblock's servers (over the SBD Link) and forward them to the GCS. 

To tnstall Apache2 web services; while ssh-ed into the server, type **sudo apt-get install apache2**

Check that Apache2 is running by typing the server IP address in your browser; you should see the Apache 2 default web page. If Apache 2 doesn’t load, troubleshoot the following:

* Ensure Apache 2 service is running: **sudo systemctl status apache2.service**
* Ensure the security group of the server is configured to allow incoming HTTP requests on port 80 (e.g. if using AWS EC2, modify the security settings through the EC2 management console)
* If the server has UFW firewall enabled, allow Apache 2 to access firewall:
Check firewall status: sudo ufw status
* If status shows that firewall is active, allow Apache 2 through the firewall using **sudo ufw allow ‘Apache Full’**
* More information on the troubleshooting and setup process can be found [here](https://geekylane.com/set-up-an-apache2-webserver-on-ubuntu-18-04-ec2-instance-aws/) and [here](https://www.cloudbooklet.com/how-to-install-apache-on-ubuntu-amazon-ec2-instance-aws/)

In order to receive information and interact with external parties, the Apache server must be configured to use the Common-Gateway-Interface (CGI). The following steps to enable CGI are taken from [this guide](https://code-maven.com/set-up-cgi-with-apache).
* Enable the cgi.load mod with **cd /etc/apache2/mods-enabled** and **sudo ln -s ../mods-available/cgi.load**
* Then reload apache2 with **sudo service apache2 reload**

Next, create a folder which Apache has [permissions to read/write/execute](https://askubuntu.com/questions/6723/change-folder-permissions-and-ownership), otherwise a ["Permission Denied" error](https://stackoverflow.com/questions/33622113/python-cgi-script-permission-denied-when-writing-file) will be thrown when it tries to read and write data: 

* The user and group that Apache belongs to is called **www-data**
* The current design of the SBD link uses a file called `buffer.txt` in the folder `/satcomms_server`, located in the server root directory. Messages from the Rock 7 server will be posted to this file, and the GCS will call Apache to read this file and pass the information to it.
* Create the folder and file in the server
* Run **chown www-data:www-data /satcomms_server** (change folder ownership) and **chown www-data:www-data /satcomms_server/** (change ownership for all files in that folder)
* Then do **ls -l /** and **ls -l /satcomms_server** to verify that the ownership of the entire folder and its files are transferred to www-data

Finaly, ensure that SBD server-based files ([sbd_from_server.py](https://github.com/yonahbox/Yonah_scripts/blob/master/AWS/sbd_from_server.py) and [sbd_to_gcs.py](https://github.com/yonahbox/Yonah_scripts/blob/master/AWS/sbd_to_gcs.py)) are present in the server's **/usr/lib/cgi-bin** folder. They should already have been copied over in the initial setup step

# Initial setup of identifiers system

The initial setup of a new system with admin can be troublesome. The setup of a new GCS expects an admin account but a fresh install of an admin account has an empty identifiers file and so will not listen to any other GCS.

Therefore, there is a considerable amount of manual intervention required when doing the initial setup of a system

### On admin
1. Setup AWS, including the admin account and syncthing
2. create a dummy identifiers file of the following form
```
{
	"ground": [
		{
			"label": "gcs1",
			"id": 1,
			"number": "gcs_number",
			"imei": "imei_number",
			"rb_serial": "serial_number",
			"telegram_id": gcs_telegram_id,
		}
	],
	"air": [],
	"sbd_details": {
		"rock7_username": "username",
		"rock7_password": "password",
		"aws_url": "url"
	},
	"admin": {
		"number": "admin_number",
		"telegram_id": "admin_telegram_id"
	}
}
```
At this stage, the gcs telegram_id is the only value that needs to be accurate.

The gc telegram_id can be found by using the [@userinfobot](https://telegram.me/userinfobot) in telegram. The bot returns `id` which has to be copied into the identifiers file.

### On GCS

During the setup, you have to cancel the script (press CTRL+C) when it asks for the admin. Then you will have to make a file at `$HOME/.self_id` containing the same number as `id` in the dummy identifiers file made before. You can now launch ogc and got to `Full menu -> Change identifiers -> Add new ground identifiers` and add the GCS properly.

This will assign the GCS with a new `id` and create a new device in the identifiers file. You can now manually remove one of the devices from the list to complete the setup.

> **Please ensure that the `ogc_admin` script is not running when editing the file.**
>
> **The `id` specified in the identifiers file should match the number in `$HOME/.self_id` of the GCS**

The identifiers file has now been initialized and new devices can be added as per normal. Manually editing the identifiers file beyond this step is highly discouraged as it can cause conflicts with syncthing and may lead to incomplete/incorrect identifiers files.