The web3.js calls from the Landing Page's javascript make requests to the Smart Contract to determine the hash of the incumbent proposal. The smart contract is also used to cast votes and add/remove voters.

The Smart Contract is essentially a class that exposes 4 methods...
* GetHash()
* CastVote(string hash)
* AddVoter(string publicKey)
* RemoveVoter(string publicKey)

...and contains a few pieces of information:
* The smart contract keeps a private variable for the hash value of the incumbent proposal
* The smart contract keeps a key-value-pair list of which hashes each voter (public key) has submitted with CastVote(..)
* The smart contract stores update logic that, at the end of each arbitrarily selected voting period, an event is fired that counts all hashes in the key-value-pair list, selects the hash that appears the most, and replaces the hash value of the incumbent proposal with this new hash value (essentially making **it** the new incumbent proposal)

Note: we still have to figure out what to do in the case of an n-way tie.