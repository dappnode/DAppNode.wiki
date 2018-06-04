# DAppNode is an infrastructure to run dapps
While you can run DAppNode on a Virtual Private Server (VPS), we **highly encourage you to run DAppNode on your own physical server**. The intention of DAppNode is to create a strong network of decentralized severs. Running DAppNode on centralized virtual servers defeats the purpose. 😉That being said, we realize it may be easiest to get started and test the system on a VPS.

# How to install DAppNode on your own hardware:

1. Download the image from [EDU will give it to you]

# How to install DAppNode on a Virtual Private Server (VPS):

For this example we'll be installing DAppNode on a [Digital Ocean](https://www.digitalocean.com/) droplet, but the process should work in any other VPS provider like AWS, Azure, etc.

### 1.) Create a 8gb+ Ubuntu 16.04.4 x64 droplet on Digital Ocean by [following their official documentation](https://www.digitalocean.com/community/tutorials/how-to-create-your-first-digitalocean-droplet).

### 2.) Install DAppNode and its dependencies
```
wget https://raw.githubusercontent.com/dappnode/DN_ISO_Generator/develop/dappnode_install.sh && sh dappnode_install.sh
```

When the installation is done and succeeded, you will be given credentials to connect to your DAppNode. Take into account that the chain will take some time to synchronize and you will not be able to do most of the actions before that.

***


# How to connect a device to your DAppNode:

### 1.) Connect to your server using the credentials that you were given by the installation process or your dappnode admin.

### 2.) Download the VPN config file. Currently it is only available for Mac and iOS devices. 

### 3.) Install the VPN. 

### 4.) Go to Network from System Preferences.

### 5.) Select VPN and click Connect. 

### 6.) Now you can do things from your VPN. For example:
* Navigate to a decentralized web: [http://baylina.eth](http://baylina.eth)
* Go to IPFS by entering [http://my.ipfs.repo.dappnode.eth:5001/webui](http://my.ipfs.repo.dappnode.eth:5001/webui) into your browser.
* Go to Parity by entering [http://my.ethchain.repo.dappnode.eth:8180](http://my.ethchain.repo.dappnode.eth:8180) into your browser. 
   Click on **Node Status** to view the status of your node. 

### 7.) Let us know how it went!
Even if it's just a message to confirm that everything is running successfully, we need your feedback to provide the best decentralized server network infrastructure possible. Please message us with questions, suggestions, or just to confirm you got your DAppNode set up: 
* Message us in our [Riot channel](https://riot.im/app/#/room/#dappnode:matrix.org)
* Make a tweet mentioning [@dappnode](https://twitter.com/dappnode) !