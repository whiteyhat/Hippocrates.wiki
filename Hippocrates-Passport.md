# Identity
## Self-Sovereign Identity
Under Hippocrates' self-sovereign identity model, patients and clinic staff who have an identifier (Public key - Private key encryption) present uniqueness claims relating to those identifiers without having to go through an intermediary. Hippocrates allows a system with self-sovereign identity through blockchain technology where no intermediary is needed.

In order for a system like this to be successful, it needs to adhere to a set of guiding principles. Hippocrates self-sovereign identity is based on [Christopher Allen’s The Path to Self-Sovereign Identity](http://www.lifewithalacrity.com/2016/04/the-path-to-self-soverereign-identity.html).

## Design
<img width="800" alt="SSI" src="https://user-images.githubusercontent.com/31220861/57960535-37d2c980-7901-11e9-8c0b-6c280c0bfb90.png">

### Step 1: Consistent User Model (Back-end)
Having a User Model that contains the required fields for a digital signature operation (address, signature and message).

### Step 2: Generate Nonces (Back-end)
For each user in the database, generate a big random integer.

### Step 3: User Fetches Their Nonce (Front-end)
Assuming MetaMask is present and unlocked, Hippocrates gets the current MetaMask account’s public address.

### Step 4: User Signs the Nonce (Front-end)
Hippocrates prompts MetaMask to show a confirmation popup for signing the message. The nonce will be displayed in this popup so that the user knows she or he isn’t signing some malicious data.

When she or he accepts it, the signature is sent to the back.

### Step 5: Signature Verification (Back-end)
Having the nonce, the public address, and the signature, the back end can then cryptographically verify that the nonce has been correctly signed by this specific user. If this is the case, then the user has proven ownership of the public address, and we can consider her or him authenticated. A JWT or session identifier can then be returned to the front.

### Step 6: Change the Nonce (Back-end)
To prevent the user from logging in again with the same signature (in case it gets compromised), we make sure that the next time the same user wants to log in, she or he needs to sign a new nonce. This is achieved by generating another random nonce for this user and persisting it to the database.

## Clinic Staff
Clinic staff identity verification is digitally automatized through a Web3 provider such as Metamask to log in the platform. Hippocrates uses an Ethereum wallet address to perform the clinic staff identification. The process is frictionless, using Metamask as a web3 provider clinic staff have private and public keys. The private key is then used to encrypt a secret random number encoded by Hippocrates as a hash. The encrypted hash -- along with other information, such as the hashing algorithm -- is the digital signature.

The reason for encrypting the secret instead of the entire message or document is that a hash function can convert an arbitrary input into a fixed length value, which is usually much shorter. This saves time as hashing is much faster than signing.

The value of a hash is unique to the hashed data. Any change in the data, even a change in a single character, will result in a different value. This attribute enables others to validate the integrity of the data by using the signer's public key to decrypt the hash.

If the decrypted hash matches a second computed hash of the same data, it proves that the data hasn't changed since it was signed. If the two hashes don't match, the data has either been tampered with in some way -- integrity -- or the signature was created with a private key that doesn't correspond to the public key presented by the signer -- authentication.

This process happens in a matter of milliseconds, as represented below:
![ezgif com-video-to-gif](https://user-images.githubusercontent.com/31220861/57887606-c8d57200-7827-11e9-8e2f-6e30ea51083c.gif)

## Patients / Legal Guardians
Patients or legal guardians identity verification is manually reviewed by the clinic staff using the passport validation guidelines. Patients or legal guardians also use a decentralised identity mechanism inspired by Private key - Public key encryption. Hippocrates is designed to work on environments with no technology infrastructure, hence it assumes the patients or legal guardians do not have access to technology. Therefore, patients or legal guardians have their identity as a digital passport stored offline in the IPFS network. However, passports are not accessible without the patient or legal guardian private key. 

Patients or legal guardians have their identity inside their Hippocrates passport certification. The first time a client or legal guardian access a Hippocrates-enabled clinic, they receive a passport in the format of a paper. This paper contains a QR code that points to the digital access for their Hippocrates passport stored in the clinic IPFS offline network and in the Ethereum blockchain. 

When the clinic staff scan the QR code, the patient's passport shows up asking for the patient private key (password) to unencrypt the passport and view the data. When the data is reviewed by the clinic staff using the passport validation guidelines, the patient or legal guardian is identified.

# Medical Record
## Introduction
Hippocrates provides a computerized collection of patient information in a digital and immutable format that facilitate sharing of patient data alway with his/her consent such as medical records, charts, medications and test results across multiple healthcare environments. Different from other EHRs, patient's health records cannot be accessed/shared without the patient's password.

## Properties
### Clinics
Examples of the numerous benefits of Hippocrates medical records in healthcare facilities include:
* Improved Quality of Care: Computerized notes are often easier to read than a physician's handwriting. This reduces the risk of errors and misinterpretations that can negatively impact the quality of patient care.

* Convenience and Efficiency: Medical and office staff no longer have to waste time sorting through cumbersome paper records. Staff can access electronic health records quickly and efficiently with just a few strokes on a keyboard and with the consent from the patients.

* Secure: The medical record is a module of the patient's passport, which is located in the IPFS distributed network. This network is private and offline with no access or entry point to corrupt the data. The patient's passport is certified in a valid transaction called by smart contracts in the Ethereum Public Ledger.

* Saving Space: Electronic health records eliminate the need to store documents in bulky file cabinets, which frees up more space in the office for medical supplies and equipment and other essentials.

### Patients or legal guardians
Examples of the numerous benefits of Hippocrates medical records in patients or legal guardians:
* Simplicity: Hippocrates assumes that patients do not have to be educated to use computers or technology. Patient's medical record lives in the Ethereum blockchain in the format of an immutable data structure. A simple QR code printed is required.

* Data ownership: Medical records require a password to unencrypt and access the data. This password is created when the medical record is generated.

# Medical Prescription
Hippocrates provides a safe health-care program implemented by a qualified health care practitioner in the form of instructions to provide a care plan for the patient. Clinic staff are able to safely prescribe into the patient’s passport. This passport can be unencrypted at any of medication/drugs distribution facility, ensure the passport authenticity using the passport validation guidelines and provide the medication in a regulated, safe and easy environment.

# Certification
