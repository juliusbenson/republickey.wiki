The user visits the landing page, accessible at some URL, to see the current version of the page (the incumbent proposal) associated with that URL.
<br><br>
The landing page comprises 3 files:
* index.html, simply containing a div and references to javascript and php files
* index.js, uses the web3.js ethereum library to make requests to the republickey smart contract on the blockchain
* index.php, I don't know how php works, but I think you can use it to grab stuff from databases, so I think that's what we'll use.
<br><br>

A basic overview of how it'll work:
* A user navigates to the URL.
* On page load, index.js uses the web3 library to compose a request to the smart contract, asking for the hash of the incumbent proposal document, and passes it to the user's ethereum wallet.
* The user presumably confirms the transaction, paying a processing fee to the ethereum blockchain.
* The hash of the incumbent proposal document is returned to the javascript web3 call, which is then passed to the php code
* The php code queries the database for the given hash, and the database returns the body of the incumbent proposal (or maybe just the URL to it?)
* The body of the incumbent proposal is passed back to the javascript, which validates the hash and fills the html div (or maybe just redirects to the given URL?)
* Either way, the user then sees the body of the incumbent proposal in their browser. It may contain any data, and therefore may be html, css, javascript, php, or indeed, any other file. Maybe even PDFs.