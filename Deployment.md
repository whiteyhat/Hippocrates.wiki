
# IPFS Network
## Required Hardware
### Android Smartphone
There are 3 required applications to download in the device:
* [Firefox](https://play.google.com/store/apps/details?id=org.mozilla.firefox)
* [IPFS Companion](https://addons.mozilla.org/es/firefox/addon/ipfs-companion/)
* [Termux](https://play.google.com/store/apps/details?id=com.termux)


Once these apps are installed in your Android device, it is time to install Go and compile IPFS-Update. 

First, you want to update Termux to its latest version. Not necessary, but why not?

`apt update  `
`apt full-upgrade -y --auto-remove  `
Then, you need to install the necessary programs via APT.

`apt install -y golang git wget  `
Now let's compile IPFS-Update.

`go get -u -v -fix github.com/ipfs/ipfs-update  `
Then, you want to add go/bin to your profile.

`nano .profile  `
The line you are going to add is the following :

`export PATH="$PATH:$HOME/go/bin"  `
To quit nano, `Volume Down` is your `CTRL`. So, press `Volume Down + X`.

To apply the changes to your .profile, use the following command :

`source .profile  `
Now, `ipfs-update` is a command that you should be able to run! However, right now, the IPFS devs don't want to distribute Android binaries so you'll have to download the Linux arm binary and put it in your go/bin.

`wget https://dist.ipfs.io/go-ipfs/v0.4.15/go-ipfs_v0.4.15_linux-arm.tar.gz  `
`tar -zxf go-ipfs_v0.4.15_linux-arm.tar.gz`
`mv go-ipfs/ipfs go/bin`
`rm -rf go-ipfs go-ipfs_v0.4.15_linux-arm.tar.gz`
With this, you should be able to run IPFS!

`ipfs init`
`ipfs daemon`
There should be a few errors every time you run it, but hey, it actually works!
### Raspberry Pi zero
## Set up the private-offline network




# Access 
## Client

### Mobile 
As described in the assumptions sections, Hippocrates assumes that at least health-care facilities staff have access to minimum technology infrastructure, such as a smartphone. Hence, Hippocrates can be accessed through mobile clients such as [https://www.htcexodus.com](HTC Exodus) or [Opera Browser](https://www.opera.com/crypto). 

Mobile clients that support [Web3](https://blockchainhub.net/web3-decentralized-web/) are required to provide secure and frictionless authentication for qualified healthcare practitioners based on self-sovereign identity. 

### Computer / Laptop 
As described in the assumptions sections, Hippocrates assumes that at least health-care facilities staff have access to minimum technology infrastructure, such as a computer. Hence, Hippocrates can be accessed through a web browser client such as [Brave](https://brave.com/) or [Mozilla Firefox](https://www.mozilla.org/). It is important to have the [MetaMask](https://metamask.io/) extension installed in the web browser.



## Server