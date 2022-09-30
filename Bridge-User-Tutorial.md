Rialto is a bidirectional bridge that connects Findora to other EVM-compatible blockchains. 

Supported paths & asset types: 
- Binance Smart Chain <> Findora (Mainnet, ERC-20 standard)
- Ethereum <> Findora (Mainnet, ERC-20 standard)
- Polygon <> Findora (Testnet, ERC-20 standard, ERC-721 standard)

This guide will walk you through how to configure the bridge (using Binance Smart Chain as an example) to move assets from Binance Smart Chain (BSC) to Findora while using your Metamask Wallet.
Below are the key steps to move assets over from a source network (such as BSC) to a destination network (such as Findora).

# How to use Rialto bridge
## 1. Go the Rialto bridge website:
https://www.rialtobridge.io/
## 2. Connect Metamask to Findora:
Goto Metamask’s “Add Network” screen and configure Metamask to connect with Findora using the settings below:
- Network Name: Findora
- RPC URL: https://rpc-mainnet.findora.org
- Chain ID: 2152
- Currency Symbol: FRA
- Block Explorer: https://evm.findorascan.io
## 3. Fund your wallet with source chain's coins for gas fee.
Taking the BSC chain as example, the Rialto bridge transactions whose assets originate from BSC chain must pay BNB gas fees on the BSC side of the bridge. Thus, you must first buy or transfer BNB tokens into your BSC Mainnet Metamask wallet. If you don’t have BNB tokens, you can buy them from an exchange like Binance.com or any other exchanges.
## 4. Transfer Tokens Across Bridge
Taking the BSC chain as an example, the following steps instruct a basic flow of the bridge transaction:
- Goto [rialtobridge.io](https://rialtobridge.io/) and connect your BSC Metamask wallet.
- Next set the “Source Network” to BSC.
- Enter the token type and token amount you wish to send from BSC to Findora.
- Enter your destination (Findora) wallet address and click “Start Transfer”.
To send the funds to the same destination wallet address (i.e. set both sending BSC address and receiving Findora address to the same value), click the “I want to send funds to my address” checkbox.
<div align="center">
<img width="600" alt="image" src="https://user-images.githubusercontent.com/6455523/193139848-5c455e25-30a3-4d13-8da0-f63d7d198086.png">
</div>

## 5. Confirm Metamask Transaction
Metamask will ask you to confirm your transaction. Click “Confirm” on the screens below.
<div align="center">
<img alt="image" src="https://user-images.githubusercontent.com/6455523/193140480-fadadd25-63ce-4dff-ac66-28ba6bd071db.png">
</div>

Confirm on the screen below as well:
<div align="center">
<img alt="image" src="https://user-images.githubusercontent.com/6455523/193140945-f87f2ba1-85f9-4093-abed-2af9e717ee1c.png">
</div>

## 6: View Transaction Details on EVM Block Explorer
To view the completed bridge transaction log, goto evm.findorascan.io. Enter your wallet address into the search bar at upper right of the block explorer and hit enter. Next, click on the “Token Transfers” tab and look for the “Token Minting” success message. A successful bridge transaction will lock your token on the BSC side of the bridge and mint a new, corresponding token on the Findora side of the bridge.
<div align="center">
<img alt="image" src="https://user-images.githubusercontent.com/6455523/193141331-c44fe6c8-6ea1-468d-8d45-fb0478c1ac96.png">
</div>


# Complementary Content 

Complementary content to help you better understand how Rialto Bridge works under the hood: 
- [Intro to Rialto Bridge](https://medium.com/findorafoundation/building-bridges-introducing-rialto-e564c6b19d6e)
- [Rialto Bridge Workshop](https://medium.com/findorafoundation/findora-rialto-bridge-workshop-recap-the-interoperability-scalability-privacy-story-f3c71312064c)
- [Bridge Architecture Deepdive](https://medium.com/findorafoundation/rialto-bridge-architecture-deep-dive-55887eaa9bb9)
- [Bridge Tutorial](https://medium.com/findorafoundation/9-findora-academy-how-to-use-rialto-bridge-a-mini-tutorial-e8b5ee5b0fa2).


