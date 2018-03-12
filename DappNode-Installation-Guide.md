# DappNode is an infrastructure to run dapps
While you can run DappNode on a virtual machine, we **highly encourage you to run DappNode on your own physical server**. The intention of DappNode is to create a strong network of decentralized severs. Running DappNode on centralized virtual machines defeats the purpose. 😉That being said, we realize it may be easiest to get started and test the system on a VM.

# How to install DappNode on your own hardware:

-- TODO --

# How to install DappNode on a Virtua Machine (VPS):

For this example we'll be installing DappNode on a [Digital Ocean](https://www.digitalocean.com/) droplet, but the process should work in any other VPS provider like AWS, Azure, etc.

### 1.) Create a 4gb+ Ubuntu 16.04.4 x64 droplet on Digital Ocean by [following their official documentation](https://www.digitalocean.com/community/tutorials/how-to-create-your-first-digitalocean-droplet).

### 2.) Install Docker CE for Ubuntu by [following their official documentation](https://docs.docker.com/install/linux/docker-ce/ubuntu/).

### 3.) Install Docker Compose for Linux by [following their official documentation](https://docs.docker.com/compose/install/).

### 4.) Install [Node 8 or 9 for Ubuntu](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions):

`curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -`  
`sudo apt-get install -y nodejs`

### 5.) Install DappNode:
`npm install -g dps_installer`  
`dps init`

<screenshot here>

Once you have DappNode installed, it's time to set up your provisioning user. 

**Provisioning user:** Enter a username for your provisioning user. 
  
**Provisioning password:** Enter a password for your provisioning user. 
  
**Continue on installation?** Use your arrow keys to select 'yes.'  

### 6.) Start the node:

`dps start`
  
### 7.) You're done! Now that the system has started, you can check to see that all the systems are running:

`dps ps`

### 8.) You can check the state of the chain:

`docker logs -t dps-core_chain`

The chain will take some time to synchronize. 


***


# How to connect a device to your dappNode:

### 1.) Connect to your server entering directly the IP address of the new generated VPS.
You can obtain this address in the VPS provider Administration Panel  

![](https://raw.githubusercontent.com/dappnode/Dappnode/1f2a41ef743f9c54e1fecc8caf83bc4a24cbaa03/doc/WhereToFindYourIPonDigitalocean.jpg)

### 2.) Login with the username and password you created. 

### 3.) Download the VPN config file. Currently it is only available for Mac and iOS devices. 

### 4.) Install the VPN. 

### 5.) Go to Network from System Preferences.

### 6.) Select VPN and click Connect. 

### 7.) Now you can do things from your VPN. For example:
* Navigate to a decentralised web: [http://baylina.eth](http://baylina.eth)
* Go to IPFS by entering `ips.eth:5001/webui` into your browser.
* Go to Parity by entering `parity.eth:8180` into your browser. 
   Click on **Node Status** to view the status of your node. 

### 8.) Please provide feedback.
Even if it's just a message to confirm that everything is running successfully, we need your feedback to provide the best decentralized server network infrastructure possible. Please message us with questions, suggestions, or to confirm you got DappNode set up: 
* Connect to the [Riot channel](https://matrix.to/#/#dappnode:matrix.org) and let us know your experience on installing DAPPNODE.
* Make a tweet mentioning @dappnode !