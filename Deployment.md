# Deployment private-offline network
- ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) **It is required to have an IPFS node running**

***

This allows IPFS nodes to only connect to other peers who have a shared secret key. We need to generate a pre-shared-key using [ipfs-swam-key-gen](https://github.com/Kubuxu/go-ipfs-swarm-key-gen):

`go get github.com/Kubuxu/go-ipfs-swarm-key-gen/ipfs-swarm-key-gen`
`ipfs-swarm-key-gen > ~/.ipfs/swarm.key`

To join the private-offline network you need to get the key file from the nodes you want them in the network and save it to `~/.ipfs/swarm.key`.

Now it is time to set up your private bootstrap nodes.vFirst, to prevent your node from even trying to connect to the default bootstrap nodes, run:
`ipfs bootstrap rm --all`
Then add your own bootstrap peers with:
`ipfs bootstrap add <multiaddr>`

**For example:**
`ipfs bootstrap add /ip4/104.236.76.40/tcp/4001/ipfs/QmSoLV4Bbm51jM9C4gDYZQ9Cy3U6aXMJDAbzgu2fzaDs64`

> What is a bootstrap node?

Bootstrap nodes are no different from all other nodes in the network apart from the function they serve data.

**Optional**
To be extra cautious, You can also set the `LIBP2P_FORCE_PNET` environment variable to 1 to force the usage of private networks. If no private network is configured, the daemon will fail to start.

Nice! We have our private-offline network ready to go.

> Having some issues to understand this?

Please, go through this extender [guide](https://medium.com/@s_van_laar/deploy-a-private-ipfs-network-on-ubuntu-in-5-steps-5aad95f7261b) to deploy a private network easily.

# Deployment of IPFS Node
## Required Hardware

### Computer / Laptop
[Download IPFS](https://dist.ipfs.io/#go-ipfs)
After downloading, untar the archive, and move the ipfs binary somewhere in your executables $PATH using the install.sh script:
```
$ tar xvfz go-ipfs.tar.gz
$ cd go-ipfs
$ ./install.sh
```
Test it out:
`ipfs daemon`

Now, open your browser and go to `http://localhost:5001/webview`

Nice, It works! Now is time to add a browser extension to maximize the usage of the private-offline network. Download the following web browser add-on:

* [IPFS Companion](https://github.com/ipfs-shipyard/ipfs-companion)

Once it is downloaded, you can browse through the Hippocrates private-offline network

### Android Smartphone
There are 3 required applications to download in the device:
* [Firefox](https://play.google.com/store/apps/details?id=org.mozilla.firefox)
* [IPFS Companion](https://addons.mozilla.org/es/firefox/addon/ipfs-companion/)
* [IPFS](https://play.google.com/store/apps/details?id=threads.server)

Once these apps are installed in your Android device, go to the IPFS app and run the daemon:
![photo_2019-05-17_12-15-35](https://user-images.githubusercontent.com/31220861/57924631-851d4f80-789d-11e9-97a8-f9eb7c450cd8.jpg)

Then, open the Firefox explorer and click on the settings tab, you will see a list of settings. Next click on `IPFS Companion`. 
![photo_2019-05-17_12-15-38](https://user-images.githubusercontent.com/31220861/57924784-fc52e380-789d-11e9-80c8-5652ff588c55.jpg)

This add-on enables everyone to access IPFS resources from locally running an IPFS node. Once the IPFS Companion is opened, you will see data from your IPFS local node, such as the address, version number or number of peers. Now click on `Open Web UI`.

![photo_2019-05-17_12-15-41](https://user-images.githubusercontent.com/31220861/57924787-fd841080-789d-11e9-9301-f0a70344ed84.jpg)

This will bring us to a website pointing to our local IPFS node management web view. If you make it to this step you have successfully configured your IPFS node.
![photo_2019-05-17_12-15-45](https://user-images.githubusercontent.com/31220861/57924789-ffe66a80-789d-11e9-9243-673bce96927d.jpg)


# Deployment of Hippocrates
Install the repository from the GitHub repository:
`sudo git clone https://github.com/whiteyhat/Hippocrates`
Add it to your IPFS node:
`ipfs add -r Hippocrates`

Now we have the repository available in our IPFS node to broadcast to the rest of the network. There are 2 ways to do it, with internet access or without it.

## At least 1 Node has internet access
If 1 node has internet access speeds up the deployment. Download the required dependencies `npm i`. Install a package manager to deploy Hippocrates by typing `sudo npm install pm2 -g`. Then deploy the node in your server typing `pm2 start Hippocrates/server.js`
## Nodes do not have internet access
If there is no internet access, the process is slightly longer. Hippocrates architecture is divided into a frontend and backend application. The frontend is located at `Hippocrates/public` while the backend is located dynamically in `Hippocrates/*` with the start endpoint in `Hippocrates/server.js`

You are required to configure your IPFS node to serve p2p HTTP proxy as a backend. The p2p command needs to be enabled in the in config:
`> ipfs config --json Experimental.Libp2pStreamMounting true`

Now, on the client, the p2p HTTP proxy needs to be enabled in the config:
`> ipfs config --json Experimental.P2pHttpProxy true`


> Remember our architecture:
1 "server" node with peer ID `$SERVER_ID` and 1 "client" node.

### On the "server" node:

First, start your application and have it listen for TCP connections on port `8080`.

Then, configure the p2p listener by running:

`> ipfs p2p listen --allow-custom-protocol /http /ip4/127.0.0.1/tcp/8080`

This will configure IPFS to forward all incoming HTTP (via URL:`/http`) streams to `127.0.0.1:8080` (opening a new connection to `127.0.0.1:$8080` per incoming stream).

### On the "client" node:

Next, have your application make a HTTP request to `127.0.0.1:8080/p2p/$SERVER_ID/http/$FORWARDED_PATH`. This connection will be forwarded to the service running on `127.0.0.1:8080` on the remote machine (which needs to be an HTTP server!) with path `$FORWARDED_PATH`. 

### Example
#### On "server" node:
`> echo -e "HTTP/1.1 200\nContent-length: 11\n\nHippocrates is here to save lives!" | nc -l -p 8080`

#### On "client" node:
`> curl http://localhost:8080/p2p/$SERVER_ID/http/`
You should now see the resulting HTTP response: Hippocrates is here to save lives!!



# Access 
## Client

### Mobile 
As described in the assumptions sections, Hippocrates assumes that at least health-care facilities staff have access to minimum technology infrastructure, such as a smartphone. Hence, Hippocrates can be accessed through mobile clients such as [HTC Exodus](https://www.htcexodus.com) or a simple web browser app [Coinbase Wallet Browser](https://wallet.coinbase.com/). 

Mobile clients that support [Web3](https://blockchainhub.net/web3-decentralized-web/) are required to provide secure and frictionless authentication for qualified healthcare practitioners based on self-sovereign identity. 

### Computer / Laptop 
As described in the assumptions sections, Hippocrates assumes that at least health-care facilities staff have access to minimum technology infrastructure, such as a computer. Hence, Hippocrates can be accessed through a web browser client such as [Brave](https://brave.com/) or [Mozilla Firefox](https://www.mozilla.org/). It is important to have the [MetaMask](https://metamask.io/) extension installed in the web browser.



## Server