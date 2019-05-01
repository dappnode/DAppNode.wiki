# DAppNode Migration guide to Open VPN  

DAppNode is continuously evolving to enhance the performance, security, and privacy delivered to #nodlers.

In this improvement path, we are proud of releasing DappNode 0.2.0 in which one of the improvements is that we migrate from l2tp to Open VPN looking for an even more convenient VPN scheme for DAppNode users. 

OpenVPN allows a much smoother operation for every user disregardless of their client machine OS. 

This is a major change in DAppNode, that breaks compatibility with the current VPN system, so we want to ensure that we provide you with all the info needed, to ensure an easy and troubleless migration.

## **Important for every user:**

* **l2tp and OpenVPN can't run at the same time**, so once you update to Open VPN, either with an installation script or using the ADMIN UI, your old credentials and VPN won´t work anymore

* Until you download your new OpenVPN ready credentials you won't be able to access the Admin UI (see exception in the last bullet point if you have a physical device with WIFI connectivity)

* The update screen will never show the end of the update as the VPN connection will be lost when the new package is installed and the ADMIN UI will stop refreshing.

* Credentials generation is slightly different, once you have used an OTP link and downloaded the credentials, those credentials will be expired and you won't be able to download them again, you will get an error if you try to access to an old link that has already been used.

* All your created devices in the former VPN version will be erased and you will have to create them again once updated to open VPN, sorry for this, we thought in a way to avoid it but it was not possible. 

* If you run DappNode in a physical server with Wifi connectivity, you will still be able to access the ADMIN UI after the update connecting your client to the DappNode wifi hotspot.

⚠️ **First thing to do, install an Open VPN Client in your device. You will need it to connect to your DappNode with your new OpenVPN credentials**

## Step by step summary 

1. Get an OpenVPN client for your machine (see recommended clients and download links below)
2. Execute the migration (either through the ADMIN UI hitting the "Update" button or via script connecting via ssh to your console)
3. Allow some minutes to complete the installation and connect via ssh to your machine
4. Copy paste the new link you will get with your OpenVPN credentials, access to it and download the credentials file (.ovpn) 
5. Double click the credentials file you just obtained in the previous step.
6. Your OpenVPN client will import the file and you can already click in "connect"
7. Once connected you can type http://my.dappnode to access the UI (the old link http://my.admin.dnp.dappnoded.eth also works). If you don´t see the complete interface just refresh the screen. 
7. Welcome to your DAppNode 0.2.0! 

If you have your DAppNode installed in a physical server with WIFI connectivity, after step 3 you will be able to connect again to your DAppNode 0.2.0 via Wifi and you can generate your new OpenVPN credentials from the devices tab. 

## Detailed explanation

## Recommended Open VPN clients

These are the recommended Open VPN clients for each OS:

* Mac os: [Tunnelblick](https://tunnelblick.net/) 
* Ios: [Open VPN connect](https://itunes.apple.com/us/app/openvpn-connect/id590379981)
* Windows: [Open VPN (community installer)](https://openvpn.net/community-downloads/)
* Android: [Open VPN for Android](https://play.google.com/store/apps/details?id=de.blinkt.openvpn)
* Linux: It's natively included in recent versions. 

## Open VPN client installation guide

- [MacOS](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#MacOS)
- [iOS](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#iOS)
- [Windows](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#Windows)
- [Android](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#Android)
- [Linux](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#Linux)

## How to upgrade to DAppNode 0.2.0 (Open VPN)

Now that you already have your OpenVPN client you are ready to update your DAppNode and receive your new OpenVPN credentials. You have three methods to upgrade and regain access to your DAppNode with Open VPN:

### Via ADMIN UI update button

With this method, once you hit the update button, your former l2tp VPN credentials won't be useful anymore and you won´t be able to access the admin UI unless you are connected to the DAppNode Wifi hotspot.

You will need to access your server via ssh, and once you do it, you will get your new credentials in the terminal screen. Please allow 10-15 minutes to make sure that the new packages are installed and running in your machine

In the update process and before hitting update, you will see a warning with a link to this info.

Hit update and wait till the update process ends, please note that the progress bars will never show the process finishing as there is a point in the migration when the ADMIN screen does not refresh data anymore as the connection to VPN is lost. 

To get your new VPN credentials, you have to login in your server either connecting a keyboard and a screen if you have it physically or via SSH if your DAppNode is installed in a VPS. Of course, if you have the port 22 of the network of your server opened you can connect to it also via ssh so you do not have o connect the keyboard/screen.  

To connect via ssh just open your client device command line and type ssh username@yourServerIP. If you have not changed the username or don't know it, the user would be "root". 

Once you are connected to the server you will find a new URL from which you will be able to download your new credentials file:

1. Access the provided link and download the ovpn file in your client machine.

![](https://i.imgur.com/Dhy9dd5.png)

2. Connect to the newly added Open VPN profile and access again your [ADMIN UI ](http://my.admin.dnp.dappnode.eth/)

### Via script: 

If you can't connect to your DAppNode server connecting to the Dappnode Wifi hotspot, this is the recommended way. If you have ssh access and feel comfortable with the terminal you will immediately get your new credentials.

1. Open your server terminal and run the following command ```sudo wget -O - https://raw.githubusercontent.com/dappnode/DAppNode_Installer/v0.2.0-alpha/build/dappnode/scripts/dappnode_install.sh | sudo UPDATE=true bash```

2. You will get a new link and QR to the web from where you have to download your new credentials 

3. Access the provided link and download the ovpn file in your client machine.

![](https://i.imgur.com/Dhy9dd5.png)

4. Connect to the newly added Open VPN profile and access again your [ADMIN UI ](http://my.admin.dnp.dappnode.eth/)

### Via WIFI hotspot

If you have a physical DAppNode and can connect your client device to the Wifi hotspot, you will find the process so easy. You can just hit update connected to the server via Wifi not VPN, and at the end of the update, you just have to go to devices and copy the new admin link to download and install your VPN credentials to connect to your DAppNode when you do not have access to the Wifi hotspot. 

## Troubleshooting

This section will be continuously updated as we detect more common issues:
  
### After connecting via ssh to my machine I get old L2TP credentials that can't be opened in my OpenVPN client. 

The new VPN package has not finished the installation and it is not running yet, so you get old credentials again. Just wait a few minutes and connect again via SSH. Once the new VPN package is running you will get your brand new OpenVPN credentials. 

### I have a message in the console saying that admin credentials expired 

Once a file with credentials is downloaded the link expires and you see that message. If for any reason you need to get new credentials, connect via ssh to the server and run the command dappnode_get dappnode_admin . 
If you get a "command not found" message you can run ```docker exec -ti DAppNodeCore-vpn.dnp.dappnode.eth vpncli get dappnode_admin```

### I can´t import the file in Linux Open VPN client.

Make sure you have the network-manager-openvpn and network-manager-openvpn-gnome packages installed. See instructions for [Linux here](https://github.com/dappnode/DAppNode/wiki/OpenVPN-Client-Guide#Linux)
    








