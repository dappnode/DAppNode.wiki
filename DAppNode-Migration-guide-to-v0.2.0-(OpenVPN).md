# DAppNode Migration guide to v0.2.0  

DAppNode is continuously evolving to enhance the performance, security, and privacy delivered to #nodlers. That is why we are releasing DappNode v0.2.0, which includes a switch from L2TP to OpenVPN. This is a more convenient VPN scheme for DAppNode users. 

We are committed to make the user experience as easy as possible, and by following this guide you will be able to upgrade despite the major change that breaks compatibility with the current VPN system without any trouble.

#### **Important warning:**

:warning: **L2TP and OpenVPN can not run at the same time**, so once you update to OpenVPN, either with an installation script or using the ADMIN UI, your old credentials and VPN will not work anymore and you will not be able to access the Admin UI. But **worry not**! Below you will find how to get credentials for OpenVPN whether you have access to your physical device or not :warning:

## Quickguide
Refer to the sections below for more detailed information

1. Get an OpenVPN client for your machine (see [recommended clients and download links below](https://github.com/dappnode/DAppNode/wiki/DAppNode-Migration-guide-to-v0.2.0-(OpenVPN)#step-1-install-an-openvpn-client))
2. Execute the migration (either through the [ADMIN UI hitting the "Update" button](https://github.com/dappnode/DAppNode/wiki/DAppNode-Migration-guide-to-v0.2.0-(OpenVPN)#method-2-via-admin-ui-update-button) or [via script](https://github.com/dappnode/DAppNode/wiki/DAppNode-Migration-guide-to-v0.2.0-(OpenVPN)#method-1-no-vpn---directly-via-wifi-hotspot-or-physical-access-to-the-server-keyboardscreen) connecting via ssh to your console)
3. Allow some minutes to complete the installation. Please note that :warning: **The update progress indicator will never show the end of the update. Since a new VPN package will be installed, the current VPN connection will be lost and the ADMIN UI will stop refreshing. Allow for a couple of minutes after this happens to make sure all packages are installed correctly and proceed to the next step** :warning:

4. Connect to your machine via a) ssh (if you don't have physical access to your DAppNode) or b) Wifi Hotspot (if you have access to your physical machine)
5. After you connect, you will immediately receive a link to your new OpenVPN credentials. Copy paste and access it to download the credentials file (.ovpn) 
6. Double click the credentials file you just obtained in the previous step.
7. Your OpenVPN client will import the file and you can already click in "connect"
8. Once connected you can type http://my.dappnode to access the UI (the old link http://my.admin.dnp.dappnoded.eth also works). If you don't see the complete interface just refresh the screen -the old interface might be in cache-. 
9. Welcome to your DAppNode v0.2.0! 



## Detailed explanation

### Step 1: Install an OpenVPN client

These are the recommended Open VPN clients for each OS:

* Mac os: [Tunnelblick](https://tunnelblick.net/) 
* Ios: [Open VPN connect](https://itunes.apple.com/us/app/openvpn-connect/id590379981)
* Windows: [Open VPN (community installer)](https://openvpn.net/community-downloads/)
* Android: [Open VPN for Android](https://play.google.com/store/apps/details?id=de.blinkt.openvpn)
* Linux: It's natively included in recent versions. 

#### Open VPN client installation guides

- [MacOS](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#MacOS)
- [iOS](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#iOS)
- [Windows](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#Windows)
- [Android](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#Android)
- [Linux](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#Linux)

### Step 2: How to upgrade to DAppNode v0.2.0 (Open VPN)

Now that you already have your OpenVPN client you are ready to update your DAppNode and receive your new OpenVPN credentials. You have three methods to upgrade and regain access to your DAppNode with Open VPN:

There are three methods depending on your level of comfort:
1. [Without VPN](https://github.com/dappnode/DAppNode/wiki/DAppNode-Migration-guide-to-OpenVPN/_edit#method-1-no-vpn---directly-via-wifi-hotspot-or-physical-access-to-the-server-keyboardscreen). The easiest way if you can either connect to your WiFi hotspot or connect a keyboard and a screen to the DAppNode server.
2. [Through VPN with the Update Button](https://github.com/dappnode/DAppNode/wiki/DAppNode-Migration-guide-to-OpenVPN/_edit#method-2-via-admin-ui-update-button). **The standard way if you connect through a client device**.
3. [Via Script](https://github.com/dappnode/DAppNode/wiki/DAppNode-Migration-guide-to-OpenVPN/_edit#method-3-via-script) if you are confortable with the terminal/command line. 

#### Method 1: No VPN - directly via WIFI hotspot or physical access to the server (keyboard/screen)

If you have a physical DAppNode and can connect your client device to the Wifi hotspot, you have it the easiest of all: 
* Just hit the `update` button wile connected to the server **via Wifi and not VPN**. 
* At the end of the update go to the `devices` tab and access the  link to download and install your newly generated OpenVPN credentials to connect to your DAppNode when you do not have access to the Wifi hotspot. 

#### Method 2: Via ADMIN UI update button

* You will find an `update` button in your Admin UI. After installing your OpenVPN client, go ahead, hit that `update` button!
* :warning: **The update progress indicator will never show the end of the update. Since a new VPN package will be installed, the current VPN connection will be lost and the ADMIN UI will stop refreshing. Allow for a few minutes after this happens to make sure all packages are installed correctly and proceed to the next step** :warning:

* After you have been disconnected from the old VPN and you have waited around 10 minutes for all the packages to deploy, you will need new VPN credentials. You can get them in 2 ways, depending on whether you have physical access to your machine and can connect your client device to the WiFi hotspot or not:
    * **I can access my server device and connect my client to the WiFi hotspot**. In this case, connect to the WiFi hotspot and generate new credentials under the "devices" tab. 
    * **I can physically access my server device but not connect to the WiFi hotspot**. Connecting a keyboard and a screen will let you access the "devices" tab to generate new credentials for your client devices. 
    * **I cannot physically access my DAppNode**. You need to access your machine via ssh, and once you do it, you will get your new credentials in the terminal screen. To connect via ssh just open your client device command line/terminal and type `ssh username@yourServerIP`. If you have not changed the username or don't know it, the user would be `root`. 

* Once you are connected to the server through one of the methods above you will find a new URL from which you will be able to download your new credentials file. Access the provided link and download the ovpn file in your client machine.

![](https://i.imgur.com/Dhy9dd5.png)

* Connect to the newly added Open VPN profile and access again your [ADMIN UI ](http://my.admin.dnp.dappnode.eth/). Remember that you can now use the shorter link [http://my.dappnode](http://my.dappnode)

#### Method 3: Via script: 

If you feel comfortable with the terminal/command line or can't connect to your DAppNode server through the Wifi hotspot, you can do the update and immediately get your new OpenVPN credentials following the next steps:

* Open your server terminal and run the following command ```sudo wget -O - https://raw.githubusercontent.com/dappnode/DAppNode_Installer/v0.2.0-alpha/build/dappnode/scripts/dappnode_install.sh | sudo UPDATE=true bash```

* You will get a new link and QR to the web from where you have to download your new credentials 

* Access the provided link and download the ovpn file in your client machine.

![](https://i.imgur.com/Dhy9dd5.png)

* Connect to the newly added Open VPN profile and access again your [ADMIN UI ](http://my.admin.dnp.dappnode.eth/)


If something goes wrong make sure you check the Troubleshooting section below!

## Troubleshooting

This section will be continuously updated as we detect more common issues:
  
#### After connecting via ssh to my machine I get old L2TP credentials that can't be opened in my OpenVPN client. 

The new VPN package has not finished the installation and it is not running yet, so you get old credentials again. Just wait a few minutes and connect again via SSH. Once the new VPN package is running you will get your brand new OpenVPN credentials. 

#### I have a message in the console saying that admin credentials expired 

Once a file with credentials is downloaded the link expires and you see that message. If for any reason you need to get new credentials, connect via ssh to the server and run the command dappnode_get dappnode_admin . 
If you get a "command not found" message you can run ```docker exec -ti DAppNodeCore-vpn.dnp.dappnode.eth vpncli get dappnode_admin```

#### I can't import the file in Linux Open VPN client.

Make sure you have the network-manager-openvpn and network-manager-openvpn-gnome packages installed. See instructions for [Linux here](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#Linux)
    








