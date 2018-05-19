# DAppNode is an infrastructure to run dapps
While you can run DAppNode on a Virtual Private Server (VPS), we **highly encourage you to run DAppNode on your own physical server**. The intention of DAppNode is to create a strong network of decentralized severs. Running DAppNode on centralized virtual servers defeats the purpose. 😉That being said, we realize it may be easiest to get started and test the system on a VPS.

# How to install DAppNode on your own hardware:

-- TODO --

# How to install DAppNode on a Virtual Machine (VPS):

For this example we'll be installing DAppNode on a [Digital Ocean](https://www.digitalocean.com/) droplet, but the process should work in any other VPS provider like AWS, Azure, etc.

### 1.) Create a 8gb+ Ubuntu 16.04.4 x64 droplet on Digital Ocean by [following their official documentation](https://www.digitalocean.com/community/tutorials/how-to-create-your-first-digitalocean-droplet).

### 2.) Install Docker CE for Ubuntu by [following their official documentation](https://docs.docker.com/install/linux/docker-ce/ubuntu/).
```
$ sudo apt-get update
$ sudo apt-get -y install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo apt-key fingerprint 0EBFCD88
$ sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
$ sudo apt-get update
$ sudo apt-get -y install docker-ce
```
### 3.) Install Docker Compose for Linux by [following their official documentation](https://docs.docker.com/compose/install/).
```
$ sudo curl -L https://github.com/docker/compose/releases/download/1.19.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
```
### 4.) Install [Node 8 or 9 for Ubuntu](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions):

```
$ curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```

### 5.) Install DAppNode:
```
$ sudo npm i -g @dappnode/dappnode 
$ dappnode init
```

<screenshot here>

Once you have DAppNode installed, it's time to set up your provisioning user. 

**Provisioning user:** Enter a username for your provisioning user. 
  
**Provisioning password:** Enter a password for your provisioning user. 
  
**Continue on installation?** Use your arrow keys to select 'yes.'  

### 6.) Start the node:

`$ dappnode start`
  
### 7.) You're done! Now that the system has started, you can check to see that all the systems are running:

`$ dappnode ps`

### 8.) You can check the state of the chain:

`$ docker logs -t dncore-dnp_ethchain`

The chain will take some time to synchronize. 


***


# How to connect a device to your DAppNode:

### 1.) Connect to your server entering directly the IP address of the new generated VPS.
You can obtain this address in the VPS provider Administration Panel  

![](https://raw.githubusercontent.com/dappnode/Dappnode/1f2a41ef743f9c54e1fecc8caf83bc4a24cbaa03/doc/WhereToFindYourIPonDigitalocean.jpg)

### 2.) Login with the username and password you created. 

### 3.) Download the VPN config file. Currently it is only available for Mac and iOS devices. 

### 4.) Install the VPN. 

### 5.) Go to Network from System Preferences.

### 6.) Select VPN and click Connect. 

### 7.) Now you can do things from your VPN. For example:
* Navigate to a decentralized web: [http://baylina.eth](http://baylina.eth)
* Go to IPFS by entering [http://my.ipfs.repo.dappnode.eth:5001/webui](http://my.ipfs.repo.dappnode.eth:5001/webui) into your browser.
* Go to Parity by entering [http://my.ethchain.repo.dappnode.eth:8180](http://my.ethchain.repo.dappnode.eth:8180) into your browser. 
   Click on **Node Status** to view the status of your node. 

### 8.) Let us know how it went!
Even if it's just a message to confirm that everything is running successfully, we need your feedback to provide the best decentralized server network infrastructure possible. Please message us with questions, suggestions, or just to confirm you got your DAppNode set up: 
* Message us in our [Riot channel](https://riot.im/app/#/room/#dappnode:matrix.org)
* Make a tweet mentioning [@dappnode](https://twitter.com/dappnode) !