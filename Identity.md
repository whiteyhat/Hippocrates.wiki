## Self-Sovereign Identity
Under Hippocrates' self-sovereign identity model, patients and clinic staff who have an identifier (Public key - Private key encryption) present uniqueness claims relating to those identifiers without having to go through an intermediary. Hippocrates allows a system with self-sovereign identity through blockchain technology where no intermediary is needed.

In order for a system like this to be successful, it needs to adhere to a set of guiding principles. Hippocrates self-sovereign identity is based on [Christopher Allen’s The Path to Self-Sovereign Identity](http://www.lifewithalacrity.com/2016/04/the-path-to-self-soverereign-identity.html).

### Clinic Staff
Clinic staff identity verification is digitally automatized through a Web3 provider such as Metamask to log in the platform. Hippocrates uses an Ethereum wallet address to perform the clinic staff identification. The process is frictionless, using Metamask as a web3 provider clinic staff have private and public keys. The private key is then used to encrypt a secret random number encoded by Hippocrates as a hash. The encrypted hash -- along with other information, such as the hashing algorithm -- is the digital signature.

The reason for encrypting the secret instead of the entire message or document is that a hash function can convert an arbitrary input into a fixed length value, which is usually much shorter. This saves time as hashing is much faster than signing.

The value of a hash is unique to the hashed data. Any change in the data, even a change in a single character, will result in a different value. This attribute enables others to validate the integrity of the data by using the signer's public key to decrypt the hash.

If the decrypted hash matches a second computed hash of the same data, it proves that the data hasn't changed since it was signed. If the two hashes don't match, the data has either been tampered with in some way -- integrity -- or the signature was created with a private key that doesn't correspond to the public key presented by the signer -- authentication.

This process happens in a matter of milliseconds, as represented below:
![ezgif com-video-to-gif](https://user-images.githubusercontent.com/31220861/57887606-c8d57200-7827-11e9-8e2f-6e30ea51083c.gif)

### Patients / Legal Guardians
Patients or legal guardians identity verification is manually reviewed by the clinic staff using the passport validation guidelines. Patients or legal guardians also use a decentralised identity mechanism inspired by Private key - Public key encryption. Hippocrates is designed to work on environments with no technology infrastructure, hence it assumes the patients or legal guardians do not have access to technology. Therefore, patients or legal guardians have their identity as a digital passport stored offline in the IPFS network. However, passports are not accessible without the patient or legal guardian private key. 

Patients or legal guardians have their identity inside their Hippocrates passport certification. The first time a client or legal guardian access a Hippocrates-enabled clinic, they receive a passport in the format of a paper. This paper contains a QR code that points to the digital access for their Hippocrates passport stored in the clinic IPFS offline network and in the Ethereum blockchain. 

When the clinic staff scan the QR code, the patient's passport shows up asking for the patient private key (password) to unencrypt the passport and view the data. When the data is reviewed by the clinic staff using the passport validation guidelines, the patient or legal guardian is identified.