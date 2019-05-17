
# IPFS Node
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


### Raspberry Pi zero
# Set up the private-offline network
This allows IPFS nodes to only connect to other peers who have a shared secret key. We need togGenerate a pre-shared-key using [ipfs-swam-key-gen](https://github.com/Kubuxu/go-ipfs-swarm-key-gen):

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

# Access 
## Client

### Mobile 
As described in the assumptions sections, Hippocrates assumes that at least health-care facilities staff have access to minimum technology infrastructure, such as a smartphone. Hence, Hippocrates can be accessed through mobile clients such as [HTC Exodus](https://www.htcexodus.com) or a simple web browser app [Coinbase Wallet Browser](https://wallet.coinbase.com/). 

Mobile clients that support [Web3](https://blockchainhub.net/web3-decentralized-web/) are required to provide secure and frictionless authentication for qualified healthcare practitioners based on self-sovereign identity. 

### Computer / Laptop 
As described in the assumptions sections, Hippocrates assumes that at least health-care facilities staff have access to minimum technology infrastructure, such as a computer. Hence, Hippocrates can be accessed through a web browser client such as [Brave](https://brave.com/) or [Mozilla Firefox](https://www.mozilla.org/). It is important to have the [MetaMask](https://metamask.io/) extension installed in the web browser.



## Server