# DAppNode Migration guide to Open VPN  

DAppNode is continously evolving to enhance the performance, security and privacy delivered to #nodlers.

In this improvement path, we are proud of releasing DappNode 0.2.0 in which we migrate from l2tp to Open VPN looking for an even more convenient VPN scheme for DAppNode users.

OpenVPN allows a much smoother operation for every user disregardless of their client machine OS. 

This is a major change in DAppNode, that breaks compatibility with the current VPN system, so we want to ensure that we provide you with all the info needed,to ensure an easy and troubleless migration.

## **Important for every user:**

* l2tp and OpenVPn can't run at the same time, so once you update to Open VPN, either with an installation script or using the ADMIN UI, your old credentials and VPN won´t work anymore

* Until you download your new credentials you won't be able to access the Admin UI (see exception in the last bullet point)

* Credentials generation is slightly different, once you have used an OTP link and downloaded the credentials, those credentails will be expired and you won't be able to download them again, you will get an error if you try to access to a old link that has already been used.

* All your created devices in the former VPN version will be erased and you will have to create them again once updated to open VPN , sorry for this, we thought in a way to avoid it but it was not possible. 

* If you run DappNode in a physycal server with Wifi connectivity,you will still be able to access the ADMIN UI after the update connecting your client to the DappNode wifi hotspot.

⚠️ **First thing to do, install an Open VPN Client in your device. You will need it to connect to your DappNode with your new OpenVPN credentials**

## Recommended Open VPN clients

These are the recommended Open VPN clients for each OS:

* Mac os: [Tunnelblick](https://tunnelblick.net/) 
* Ios: [Open VPN connect](https://itunes.apple.com/us/app/openvpn-connect/id590379981)
* Windows: [Open VPN (community installer)](https://openvpn.net/community-downloads/)
* Android: [Open VPN for Android](https://play.google.com/store/apps/details?id=de.blinkt.openvpn)
* Linux: Included in Ubuntu recent versions. 

## Open VPN client installation guide

For connecting to DAppNode 0.2.0 OpenVPN, you will need to have a client that supports the OpenVPN protocol in every device with which you´d like to connect to your DAppNode.

Depending on your OS these are the instructions for installing our recommended OpenVPN clients. 

### Linux

#### Ubuntu / NetworkManager

OpenVPN comes installed in Ubuntu recent versions, but to be sure, follow these steps. Run the terminal application:

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/ubuntu1.png">
</p>


Install OpenVPN and plugin for NetworkManager:

    sudo apt-get install network-manager-openvpn-gnome openvpn

Once the installation is complete, restart Network Manager by typing:

    sudo service network-manager restart

Go to "Settings -> Network" and click to the "+" button to add a VPN connection:
<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/ubuntu2.png">
</p>

Select "Import from file..."

 <p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/ubuntu4.png">
</p>

Browse the filesystem to select the downloaded file:
<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/ubuntu3.png">
</p>

Add the profile with the default settings:

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/ubuntu5.png">
</p>

Now you can connect selecting the profile from the network tray icon:
<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/ubuntu6.png">
</p>


### MacOS

The recommended OpenVPN client is Tunnelblick and you can download it [here](https://tunnelblick.net)

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/blob/OpenVPN-client-installation-instructions/doc/openvpn/Mac1.png">
</p>

Once you have followed the steps to install the tunnelblick client in your MAC, download the file from the URL given in the console to download the OVPN file with your credentials. 

If you have already downloaded the config file before installing Tunnelblick, you can select the "I have a config file" option and browse to its location. If not, once you have downloaded the OVPN file, just double click on it and Tunnelblick will add the config for you.

Select your preferred option about the users that will have access to the config. 

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/blob/OpenVPN-client-installation-instructions/doc/openvpn/MAC4.png">
</p>

The system will probably ask for your admin password to install the VPN configuration, and it is done!

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/blob/OpenVPN-client-installation-instructions/doc/openvpn/MAC5.png">
</p>


Just open Tunnelblick in your MAC and click on Connect DAppNode.

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/blob/OpenVPN-client-installation-instructions/doc/openvpn/MAC6.png">
</p>


Once connected you can already access http://my.admin.dnp.dappnode.eth with your new OpenVPN connection!

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/blob/OpenVPN-client-installation-instructions/doc/openvpn/MAC8.png">
</p>


### iOS

The recommended OpenVPN client is OpenVPN Connect and you can download it [here](https://itunes.apple.com/us/app/openvpn-connect/id590379981?mt=8)

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/blob/OpenVPN-client-installation-instructions/doc/openvpn/ios1.PNG">
</p>

Once you have installed it you can just scan the QR code and hit download:

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/blob/OpenVPN-client-installation-instructions/doc/openvpn/ios4.jpg">
</p> 

and click in "Open in OpenVPN"

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/blob/OpenVPN-client-installation-instructions/doc/openvpn/ios5.PNG">
</p> 

Tap the add button and name your connection

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/blob/OpenVPN-client-installation-instructions/doc/openvpn/ios7.PNG">
</p> 

The phone will ask you permission for OpenVPN to add a configuration profile , please do.

And it is done, you can just connect to your new OpenVPN now

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/blob/OpenVPN-client-installation-instructions/doc/openvpn/ios9.PNG">
</p> 
  
After a few seconds, you will see in the OopoenVPN interface that you are connected. You can either connect to your server through the OpoenVPN app or directly from the phone´s "VPN" menu in "Settings"

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/blob/OpenVPN-client-installation-instructions/doc/openvpn/ios10.PNG">
</p> 

Once connected you can access http://my.admin.dnp.dappnode.eth with your new OpenVPN connection!

### Android

Install **OpenVPN for Android** from [Google Play](https://play.google.com/store/apps/details?id=de.blinkt.openvpn) or [F-Droid](https://f-droid.org/en/packages/de.blinkt.openvpn/):

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/android1.jpg">
</p>

Download the OpenVPN profile from the URL or scanned QR code:

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/android2.jpg">
</p>

Open the downloaded file and import it to the application, then save it with your preferred name:

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/android3.jpg">
</p>

Select the saved profile to connect to it:

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/android4.jpg">
</p>

Accept the connection request:

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/android5.jpg">
</p>

You should see a connection log similar to this:

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/android6.jpg">
</p>

Once connected, you should be able to browse the DAppNode Admin page:

[http://my.admin.dnp.dappnode.eth](http://my.admin.dnp.dappnode.eth)

<p align="center">
    <img width="300" src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/android7.jpg">
</p>



### Windows

Download the recommended client for [OpenVPN WINDOWS INSTALLER (NSIS)](https://openvpn.net/community-downloads/) and follow the steps to install it:

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/windows1.png">
</p>

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/windows2.png">
</p>

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/windows3.png">
</p>

Download the file from the provided link by the DAppNode administrator.

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/windows4.png">
</p>

Run the OpenVPN GUI program:

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/windows5.png">
</p>

Select "Import file..." from the tray bar icon (right click):

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/windows6.png">
</p>

Select the downloaded file:

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/windows7.png">
</p>

Finally, select "Connect" from the tray bar icon menu:

<p align="center">
    <img src="https://github.com/dappnode/DAppNode/raw/master/doc/openvpn/windows8.png">
</p>


## How to upgrade to DAppNode 0.2.0 (Open VPN)

Now that you already have your OpenVPN client you are ready to update your DAppNode and receive your new OpenVPN credentials. You have three methods to upgrade your DAppNode to Open VPN:

### Via script: 


If you can't connect to your DAppNode server connecting to the Dappnode Wifi hotspot, this is the recommended way. If you have ssh access and feel comfortable with the terminal you will inmediately get your new credentials.

1. Open your server terminal and run the following command ```sudo wget -O - https://raw.githubusercontent.com/dappnode/DAppNode_Installer/v0.2.0-alpha/build/dappnode/scripts/dappnode_install.sh | sudo UPDATE=true bash```

2. You will get a new link and QR to the web from where you have to download your new credentials 

3. Access the provided link and download the ovpn file in your client machine.

![](https://i.imgur.com/Dhy9dd5.png)

4. Connect to the newly added Open VPN profile and access again your [ADMIN UI ](http://my.admin.dnp.dappnode.eth/)

### Via ADMIN UI update button

With this method once you hit the update button, your former l2tp VPN credentials won't be useful anymore and you won´t be able to access the admin UI, unless you are connected to the DAppNode Wifi hotspot.

You will need to access to your server via ssh, and once you do it, you will get your new credentials in the terminal screen. 

In the update process and before hitting update, you will see a warning with a link to this info.

Hit update and wait till the update process ends.

Just open your client device command line and type ssh username@yourServerIP. If you have not changed the username or don't know it, the user would be "root". 

Once you are connected to the server you will find a new URL from which you will be able to download your new credentials file:

1. Access the provided link and download the ovpn file in your client machine.

![](https://i.imgur.com/Dhy9dd5.png)

2. Connect to the newly added Open VPN profile and access again your [ADMIN UI ](http://my.admin.dnp.dappnode.eth/)

### Via WIFI hotspot

If you have a physical DAppNode, and can connect your client device to the Wifi hotspot, you will find the process so easy.You can just hit update connected to the server via Wifi not VPN, and at the end of the update you just have to go to devices and copy the new admin link to download and install your VPN credentials to connect to your DAppNode when you do not have access to the Wifi hotspot. 

## Troubleshooting
  
* I do not get a QR link after running the installation script 

    Reconnect to the server via ssh and you should get it

* The admin credentials expired 

    Connect via ssh to the server and run the command dappnode_get dappnode_admin

* I can´t import the file in Linux

    Make sure you have the network-manager-openvpn package installed.(see instructions for Linux in this article)
    








