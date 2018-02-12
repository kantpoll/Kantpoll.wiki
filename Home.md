# Help

## Possible uses

To make research institutes more reliable by preventing them from manipulating opinion polls.

To keep donations confidential, allowing them to be disclosed only to the competent authorities.

To increase the transparency of the donations received by the candidates, making difficult the existence of slush funds.

To make elections transparent and not subject to censorship, since they are decentralized. In the medium term, we expect that our project can be used in small and medium-sized elections, such as elections for university presidents or for party leaders.

## What the user needs to download

We think that users should download only one desktop app. It will include a local server for interaction with IPFS and Geth, a Chrome extension (which also works on Mozilla Firefox and Opera) and the IPFS and Geth binary files.

## Voters registration

Most of the e-voting systems today rely on authentication by verifying user's face and id photos. In our project, we currently have authentication by mobile number and email (still to be implemented) through the Facebook Account Kit service. 
In order to make this work, we have created the role of the "login provider", a service that is external to the open-source project (kantcoin.org). In our case (kantcoin.com), a service that uses Amazon's Lambda and DynamoDB. 
The idea is that the creator of the campaign can freely choose the login provider. For example, he or she could use as login provider a service offered by his or her country's electoral authority. So the voter would log in (which in our project means to create a "vault" whose public key [address] is stored in a database [or blockchain, in the future] of the login provider) with his electoral document and would be able to participate in any campaign created within that campaigns community (another name for the login provider, used when referring to campaigns, not voters).
We will provide in the future an API for third party login providers / campaigns communities.

## Giving the right to vote

Authorization to participate in an election campaign occurs after verification of the voter's username. This name currently consists of a mobile number. This does not guarantee voter uniqueness, but it works as a proof of concept. The Account Kit also allows e-mail authentication, which is a more adequate way to guarantee voter uniqueness.

To make this work, it is necessary that the validation logic be embedded in the user name, so that we can check if a user is able to participate in a campaign through a regular expression. To make this clearer, let's give some examples (regular expression - user groups that can participate in the campaign):

Telephones with the prefix 1-415 - residents of San Francisco.
Emails ending with @stanford.edu - members of this university.

Besides validating the user name with a regular expression, the campaign creator checks if the voter has the symmetric key that is associated with that username in a login provider. This is done by checking the signature of a standardized message. If everything is OK, the campaign creator will grant the user the right to vote.

## Choosing a group

Before the voter  can vote or donate to any candidate, he or she must choose a group. Currently, groups can consist of up to 12 members. Increasing this number would lead to a more time consuming process for validating ring signatures. Within each group, its members have the same weight. However, the donated amount can vary between groups.

Groups may represent distinct social groups or may be anonymous. The voter can choose whichever group he or she wants. However, the voter can only participate in groups whose donation value is the same as theirs.

Examples of groups:
Women (donation value: 100 finney)
Men (donation value: 120 finney)

The value of each group as well as its description is defined by the creator of the campaign. Values ​​are expressed in finney (one thousandth of ether)

## Symmetric key to interact with the blockchain

Voters (including the campaign creator) have a symmetric key with which they call the blockchain methods. This key is generated from a mnemonic, a username, and a password. Some methods can be called without spending gas; others, since they modify the status of the blockchain, require that a certain amount of gas be expended.

The longer a user remains connected to a campaign, with Geth running, the more ether he or she will accumulate. With more ether they will be able to call more methods. The creator of the campaign must remain connected all the time in order to register all voters and candidates. He or she will make the most of the changes to the status of the blockchain. Group administrators should also remain connected all the time to receive voters' votes and donations.

## Symmetric key to send votes

As well as the symmetric key to interact with the blockchain, it is generated from the same mnemonic, username and password. However, while the private key that interacts with the blockchain has 32 bytes, this key has 38 bytes.

## Private key protection

Private keys are stored in the session storage of the user's browser. Every time he or she closes the Kantcoin tab and reopens it, he or she must log in again with his or her user name and password. The mnemonic (12 words stored in a file along with a hashcode used for authentication) is called a vault to emphasize the importance of having it stored in a secure location, such as in an (encrypted) USB flash drive.

A restrictive Content Security Policy (CSP) was adopted in order to avoid most types of malicious code injections:

`script-src http: // localhost: 1985; style-src http: // localhost: 1985 'unsafe-inline'; child-src 'none'; object-src 'none'; form-action http: // localhost: 1985; connect-src http: // localhost: 1985 http: // localhost: 8080 http: // localhost: 8545 https://ipfs.io; worker-src 'none'`

In addition, we are using a Chrome extension to prevent other extensions from having access to the Javascript variables in the page, including the above mentioned private keys.

## Group chairpersons

Group chairpersons are Kantcoin network nodes who check and send votes and donations. They exist to make campaigns more scalable. Since we need to wait a few seconds to check each vote, performing all the checks of a ten thousand voters campaign, with just one computer, could take a whole day. If these votes are sent diffusely, this performance limitation may not be noticeable. However, in larger campaigns, we will need to distribute this processing.

## Group chairpersons registration

Group chairpersons need to be listening to Whisper messages in order to receive votes and donations. In addition, they need to register their Whisper addresses along with their Ethereum addresses into the blockchain. Besides that, the campaign creator must attribute groups to group chairpersons so that voters will know to whom send their votes.

Another role that these group chairpersons perform is to allow users to be able to connect to a campaign. For this, their enodes must be listed on an IPNS page.

## Sending votes

Votes are sent, via the Whisper communication protocol, to group chairpersons. Votes are then stored locally, reordered and sent all at once to the blockchain, so that it is not possible to know when each one was sent to the group chairperson. This is an additional security measure in case of Whisper's metadata protection is compromised.

## Vote verification

Each vote or donation is associated with a unique ring signature. This signature allows group chairpersons to verify if a vote or donation comes from a group, but it does not allow to identify the author of that signature.

At each round, there is a standard message to be sent by all voters. If the same voter sends a vote or donation more than once, it will be easily detected. So that we can guarantee the anonymity of the voter and, at the same time, the reliability and transparency of the voting.

## Vote confirmation

There is a problem in the previous verification step. We can not guarantee that the group chairperson will store the votes and donations to the correct candidates. For this reason, there is a confirmation step.

If a group chairperson attempts to defraud a vote, the voter will be able to automatically send an error message to the blockchain. This error message will block the allocation of votes and donations to candidates within that group.

If this happens, the creator of the campaign should close that group, check what happened, create a new group to 'orphan' voters join. Possibly he or she can remove the voting right of the voter who sent the message if it was a fraud. And, finally, he or she should unstop the round (ballot), so that these voters can send their votes. To perform these steps, the creator of the campaign will need to have some knowledge about Javascript.

The confirmation step occurs after the round (ballot) is stopped by the creator of the campaign. The voters should then open the candidates page and check if the "confirming" or "confirmed" warning appears in front of their candidate's name. Verification happens automatically, but voters need to open that page.

## Vote allocation

In order for the votes and donations to be assigned to the candidates, the creator of the campaign must first close the round. Then, group chairpersons must call the "pre-commit", "commit", and "send votes" methods.

## Candidate registration

Candidates are registered by the creator of the campaign, who inserts the candidates' data into the candidates IPNS page. For each round new candidates must be inserted.

For example, in a given campaign, ten candidates compete in the first round. In the second round, only two of them compete.

A campaign may have up to five voting rounds and five donation rounds.

## Candidate profile

Candidates may use a WYSIWYG editor to create their profiles. They can insert tables, links, images, and they can also change the font and style of the text through this editor. If they prefer, they can edit their profiles' HTML code directly. However, for their own safety, some HTML elements are automatically removed, since they are displayed on the "My Profile" page. 

In the future, customizable profile templates will be available.

## Donations

Donations can be seen as a kind of weighted vote. They can be divided up to five times, allowing the donor to donate the same amount of money to up to five candidates.

Nothing prevents donors from donating more than once to the same candidate, however they must donate in each donation round. If they forget to donate in one of the rounds, the donation amount for that round will be lost. We still have to decide what will happen to not donated values, to whom they should be given.

One important piece of information is that the total donation value must be divisible by the number of rounds. This is necessary to avoid fractions that would be donated to anyone.

## Contract to receive donations (to be implemented)

This contract will be located on Ethereum mainnet. Donors must transfer an amount of ether to the campaign. This amount shall be blocked while the donations are not validated.

After a deadline, if donations are not validated, the blocked amount will be returned to the donor (after subtracting the gas necessary to carry out this transaction).

Each campaigns community may have one (or more) contract(s) to receive donations. Fees may be charged and additional services may be offered.

## Attributing a donation amount to a donor

When granting the right to vote to a voter, the creator of the campaign should check, in the contract to receive donations, what was the amount transferred by that voter to that campaign. Then, the voter will be given the right to participate in a group whose donation amount is the same as that amount he or she has transferred.

Currently, every voter receives zero finney as a donation right. This means that they can not make donations.

## Donations validators (to be implemented)

After a donation round is finished, the creator of the campaign must submit to the "donation contract" a donations transfer order, with a list of candidates and the respective values to be transferred to each one.

Two (or more) network nodes will play the role of donations validators. These validators must insert, into a previously defined IPNS address, the same donations transfer order. This IPNS address will then be checked by an oracle. For example, oraclize.it.

We recommend that these validators be controlled by trusted institutions, such as government agencies, non-governmental organizations or well-established companies.

## Demographics

After the votes and confirmations are sent by the voters, the group chairperson will finalize the round (ballot) for that group. At that point, he or she will also call a method of the voting contract that will count the votes of a certain group category in a given round in relation to each candidate.

Let us give an example to clarify this. In one campaign, 60 percent of women voted for candidate A and 40 percent for candidate B in the second round. While 70 percent of men voted for candidate A and 30 percent for candidate B. This kind of statistics will be possible with this project.

This data can be viewed in the future in tools such as Tableau Public.

## Campaign Creation

When a campaign is created, a new, exclusive blockchain is created.  This means that all users who connect to a campaign will have a copy of all the transactions (votes, confirmations, etc) that will occur within that campaign.

In addition, the campaign will have an IPNS address where relevant information will be stored, such as the enodes needed to connect to the blockchain.

The campaign should also be stored in a campaign community (which can be understood as a campaign search engine). In the campaign community, an id will be linked to an IPNS address, which contains other data needed to interact with the campaign.

In order to allow users to make donations within a campaign, an identifier address should be inserted into a mapping in the donations contract.


## Campaign's data stored on IPFS

IPFS is being used to store data that is not part of the voting or donation process. For example, the description of the campaign, the enodes of group chairpersons, and lists of candidates and parties.

## Campaign's data stored in the blockchain

The data stored in the blockchain are basically composed of votes, confirmations, candidates' vote balances, groups composition and voter's data (e.g. public key).

## How the campaign is located

Through the campaign communities. Searching for the campaign id, we can find the address of its IPNS page, where all other relevant data can be found.

## Internationalization

There is a file where all the user interface strings are. These strings are currently available in English, Portuguese, and French (soon).

## Customization

Virtually all HTML UI code is in the same file. Javascript codes access elements of this HTML file, but do not change it, only display content. We want to facilitate the customization of the campaigns [and eventually allow different HTML codes to be stored in a contract in an Ethereum test network].

## Databases that can be replaced by blockchains

A database that we are using to store data for login providers/campaign communities can be eventually replaced by contracts on Ethereum test networks. Two tables are particularly important: the one that stores the user names and their public keys (addresses) and the one that stores the id of the campaigns and their IPNS pages.

Currently both tables are in a NoSQL database in the AWS DynamoDB.

## List of challenges to be faced

Issue: Installing Geth and IPFS is a problem, since these files are heavy, about 30 megabytes each, which can increase file transfer costs.
Solutions: Universities and other organizations can help by serving as mirrors (it depends on third party collaboration) or we can create an installer that downloads these binary files (much more laborious).

Issue: At the moment of assigning an amount of money to the donor, the creator of the campaign should consult the Ethereum mainnet through a service that interfaces with that network. For example, the infura.io. Should we use a node connected to the Ethereum network (full node) and make it available at our login provider (kantcoin.com) or should we use third-party services?

Issue: IPFS pages can often not be found quickly using Go IPFS. When this happens, we are accessing the IPFS pages through the web service ipfs.io, again depending on third-party services.

