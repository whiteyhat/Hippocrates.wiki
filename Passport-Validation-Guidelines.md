## Validate source authenticity 
![Untitled Diagram](https://user-images.githubusercontent.com/31220861/57959801-66e73c00-78fd-11e9-8b68-4feac3d46c2a.png)
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/57959801-66e73c00-78fd-11e9-8b68-4feac3d46c2a.png)
1. The content hash from the Hippocrates passport must be the same as the hash inside the data of the decoded smart contract input identified by the transaction hash (represented above with a green arrow).

2. The transaction hash must match the transaction hash in the passport (represented above with a purple arrow). 

3. The transaction date and time from the passport must match with a maximum difference of 1-5 seconds with the transaction (represented above with a brown arrow).


## Validate signature authenticity 
![Untitled Diagram (2)](https://user-images.githubusercontent.com/31220861/57959989-55eafa80-78fe-11e9-9766-634832ba2109.png)
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/57959989-55eafa80-78fe-11e9-9766-634832ba2109.png)
1. Using [Etherscan](https://etherscan.io/verifySig) verify the same wallet address from **(a) the Passport Emitter section** and **(b) the transaction hash**, match identically to the Hippocrates staff page, which can be found in the digital platform (represented in the example from above with the green arrows).

## Validate medical record authenticity
![Untitled Diagram (1)](https://user-images.githubusercontent.com/31220861/57959988-54213700-78fe-11e9-8b36-0b2cc940737c.png)
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/57959988-54213700-78fe-11e9-8b36-0b2cc940737c.png)
1. Assert that the link from the passport points to `https://ipfs.io/ipfs/` + `<content_hash>`, as displayed above with a brown arrow.

2. Verify that the medical record from the location `https://ipfs.io/ipfs/` + `<content_hash>` is identical to the medical record from the Hippocrates passport, as represented above.
## Validate Smart Contract authenticity
![Untitled Diagram (3)](https://user-images.githubusercontent.com/31220861/57959992-584d5480-78fe-11e9-9be7-9f6025ef0353.png)
###### [Open Picture in full screen](https://user-images.githubusercontent.com/31220861/57959992-584d5480-78fe-11e9-9be7-9f6025ef0353.png)
1. Verify the same wallet address from **(a) the Passport Emitter section** and **(b) the transaction hash**, match identically to the Hippocrates staff page, which can be found in the digital platform (represented in the example from above with the green arrows).

2. Verify that the smart contract utilised to store the content hash of the patient data is the same smart contract to the one located on the staff page, which can be found in the digital platform (represented in the example from above with the blue arrows).