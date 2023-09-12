Follow these steps to interact with the Polkadot Wallet snap
[example dApp](https://polkadot.snap.chainsafe.io/). The
[source code](https://github.com/ChainSafe/metamask-snap-polkadot/tree/master/packages/example)
for the example dApp is available as part of this repository. This guide assumes
that MetaMask is [installed](https://metamask.io/download/) and properly
configured.

## Connect to MetaMask

Click the webpage button labeled "CONNECT TO METAMASK"

[[/images/demo-app-usage-01.png|Connect to MetaMask]]

## Review & Accept Third-Party Software Notice

Click the arrow to view the entire third-party software notice and, if you
accept it, click the MetaMask "Third-party software notice" button labeled
"Accept" to accept the MetaMask third-party software notice.

[[/images/demo-app-usage-02.png|Review 3rd-Party Software Notice]]
[[/images/demo-app-usage-03.png|Accept 3rd-Party Software Notice]]

## Review & Accept Connection Request

Review the connection request and, if you accept it, click the MetaMask
"Connection request" button labeled "Connect" to accept the Polkadot Wallet snap
connection request.

[[/images/demo-app-usage-04.png|Connection Request]]

## Review Snap Permissions & Begin Installation

Click the arrow to view the entire list of permissions required by the Polkadot
Wallet snap and, if you accept them, click the MetaMask "Install snap" button
labeled "Install" to begin installing the Polkadot Wallet snap.

[[/images/demo-app-usage-05.png|Review Permissions]]
[[/images/demo-app-usage-06.png|Begin Installation]]

## Confirm Elevated Permissions & Complete Installation

Because the Polkadot Wallet snap has permission to control accounts for the
Polkadot & Kusama Networks (whose tokens carry real economic value), it's
necessary to review and confirm this elevated level of access. If you accept
this elevated of access, check the boxes and click the MetaMask "Proceed with
caution" button labeled "Confirm" to confirm the elevated level of access and
install the Polkadot Wallet snap. Click the MetaMask "Installation complete"
button labeled "OK" to continue to the example dApp.

[[/images/demo-app-usage-07.png|Review Elevated Permissions]]
[[/images/demo-app-usage-08.png|Confirm Elevated Permissions]]
[[/images/demo-app-usage-09.png|Installation is Complete]]

## Review Account Details

The Polkadot Wallet snap is configured to default to the
[Westend Network](https://wiki.polkadot.network/docs/maintain-networks#westend-test-network),
which is the official test network of the Polkadot ecosystem. Notice the address
& the public key for the account that were derived using the entropy from your
MetaMask seed phrase. The address will change depending on the selected
network - for this example, only the Westend Network is used. The public key
does _not_ depend on the network and will always be the same. As with all
asymmetric cryptography systems, the public key is complemented by a private
key, which will be used to sign a message in the next step.

[[/images/demo-app-usage-10.png|Account Details]]

## Sign a Message with Your Private Key

Type a message of your choosing in the example dApp's "Sign custom message" text
field and click the "Sign custom message" button labeled "SIGN". Review the
MetaMask notification that describes the action that will be taken and, if you
approve, click the MetaMask button labeled "Approve". Review the resulting
signature; click the "Message signature" button labeled "OK" when you have
finished reviewing the resulting signature.

[[/images/demo-app-usage-15.png|Sign a Message]]
[[/images/demo-app-usage-16.png|Approve MetaMask Notification]]
[[/images/demo-app-usage-17.png|Review Signature]]

## Acquire Tokens for the Westend Test Network

Go to the [faucet](https://paritytech.github.io/polkadot-testnet-faucet/westend)
for the Westend Network and enter the **address** (_not_ the public key) for
your [account](#review-account-details). If you are not a robot, check the box
labeled "I'm not a robot" (the faucet for the Westend Network does not currently
support robots 🤖). Click the Westend faucet button labeled "Get some WNDs".

Optionally, you can view the transaction (extrinsic) details for the faucet
transaction. If you'd like to view these details, click the Westend faucet
button labeled "See transactions details".

Return to the example dApp and review your account balance - it should be 10
WNDs.

[[/images/demo-app-usage-11.png|Enter Account Address]]
[[/images/demo-app-usage-12.png|Review Faucet Confirmation]]
[[/images/demo-app-usage-13.png|Review Faucet Transaction]]
[[/images/demo-app-usage-14.png|Review Updated Balance]]

## Transfer Tokens to Another Account

Enter a valid Westend Network address in the example dApp's "Transfer" text
field labeled "Recipient" - for example, use the address of the Westend faucet:
`5HpLdCTNBQDjFomqpG2XWadgB4zHTuqQqNHhUyYbett7k1RR`. In the "Transfer" text field
labeled "mWND" enter a relatively small (e.g. 10) number that represents the
number of _milli_-tokens to transfer. Click the "Transfer" button labeled
"SEND". Review the MetaMask notification that describes the action that will be
taken and, if you approve, click the MetaMask button labeled "Approve". After a
second or two, a dialog with transaction details will appear at the bottom of
the page. Several seconds later, transaction details will appear in the example
dApp's "Account transaction" section - if they don't appear automatically try
refreshing the example dApp (you will need to click the button labeled "CONNECT
TO METAMASK" again in order to refresh the example dApp).

[[/images/demo-app-usage-18.png|Enter Account Address]]
[[/images/demo-app-usage-19.png|Review Faucet Confirmation]]
[[/images/demo-app-usage-20.png|Review Faucet Transaction]]
[[/images/demo-app-usage-21.png|Review Account Changes]]

## Conclusion

That concludes the Polkadot Wallet snap example dApp demo. If you have any
questions or believe you have found an error or bug, please
[open an Issue](https://github.com/ChainSafe/metamask-snap-polkadot/issues/new).

🦊 🫰 🔴
