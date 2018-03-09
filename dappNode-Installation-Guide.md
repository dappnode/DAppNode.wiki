# dappNode is an infrastructure to run dapps
While you can run dappNode on a virtual machine, we **highly encourage you to run dappNode on your own physical server**. The intention of dappNode is to create a strong network of decentralized severs. Running dappNode on centralized virtual machines defeats the purpose. 😉That being said, we realize it may be easiest to get started on a VM.

## How to install dappNode on a VM

For this example we'll be installing dappNode on a [Digital Ocean](https://www.digitalocean.com/) droplet, but the process will be similar for any VM.

### 1.) Create a 4gb+ Ubuntu 16.04.4 x64 droplet on Digital Ocean by [following their official documentation](https://www.digitalocean.com/community/tutorials/how-to-create-your-first-digitalocean-droplet).

### 2.) Install Docker CE for Ubuntu by [following their official documentation](https://docs.docker.com/install/linux/docker-ce/ubuntu/).

### 3.) Install Docker Compose for Linux by [following their official documentation](https://docs.docker.com/compose/install/).

### 4.) Install [Node 8 or 9 for Ubuntu](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions):

`curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -`  
`sudo apt-get install -y nodejs`

### 5.) Install dappNode:
`npm install -g dps_installer`  
`dps init`

<screenshot here>

Once you have dappNode installed, it's time to set up your provisioning user. 

**Provisioning user:** Enter a username for your provisioning user. 
  
**Provisioning password:** Enter a password for your provisioning user. 
  
**Continue on installation?** Use your arrow keys to select 'yes.'  

### 6.) Start the node:

`dps start`
  
### 7.) Now that the system has started, you can check to see that all the systems are running:

`dps ps`

### 8.) Check the state of the chain:

`docker logs -t dps_core-chain`

Now we need to wait until the chain is synchronized. 

***

### **Questions?** Reach out to us in the [dappNode Riot room](https://riot.im/app/#/room/!mkralmUroXnXcRlisI:matrix.org).
