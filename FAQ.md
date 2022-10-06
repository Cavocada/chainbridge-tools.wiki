<details>
<summary>1. Are there any fees for using the Rialto Bridge?</summary>
<p>
Rialto Bridge Fee consisted of 2 parts: the first part is to reimburse the relayers for paying the transaction fee on Findora (and Rialto waives this fee right now); the second part is to reimburse the transaction fee, i.e. contract call to Rialto bridge on foreign chains like Ethereum, (and users pay for this fee).

For a BSC->Findora transfer, the cost is 330 FRA tokens (~.01 USD);
For an Ethereum->Findora transfer, the cost is 2000 FRA tokens (~around $6.5 USD). There is a gas fee reimbursement program for all new users who use the bridge to migrate their assets to the Findora ecosystem.
</p>
</details>


<details>
<summary>2. How much reimbursement can I get from the reimbursement program?</summary>
<p>
The Findora Foundation has launched a $5 million Reimbursement Program to encourage the usage of the bridge. When a user transfers assets to Findora for the first time (i.e. Ethereum->Findora, BNB Smart Chain -> Findora, etc.) his/her wallet is eligible for reimbursement payment. 

However, there is a cap of $120 worth of FRA tokens for each reimbursement. Only 1 reimbursement per wallet per eligible bridge path. For more details, please check [here](https://discord.com/channels/789009413976883220/1022841707374583869/1022841707374583869).
</p>
</details>

<details>
<summary>3. How long does a transaction on Rialto Bridge take?</summary>
<p>
Wait time can vary depending on the network situation when the transaction is submitted. The average wait time for a Findora<>Binance Smart Chain transaction to finalize is less than 10 minutes; the average wait time for a Findora<>Ethereum transaction to finalize is less than 15 minutes
</p>
</details>


<details>
<summary>4. How do I get help?</summary>
<p>
Please first read the [bridge wiki](https://github.com/Cavocada/chainbridge-tools/wiki) if you have any questions. The fastest way to get a response is to go to the [Findora Discordl](https://discord.com/invite/findora).
</p>
</details>

<details>
<summary>5. What is the Rialto bridge?</summary>
<p>
Rialto Bridge is a modular multi-directional blockchain bridge to allow data and value transfer between a number of blockchains. This should enable users to specify a destination blockchain from their source chain and send data to that blockchain for consumption on the destination chain. Essentially, it lets you transfer tokens (ERC-20 and ERC-721) from various chains to and from Findora. 
</p>
</details>


<details>
<summary>6. What is Rialto used for?</summary>
<p>
Rialto’s main purpose is to enable the transfer of assets from any EVM compatible chains to Findora (and vice-versa). Currently open on Ethereum and BNB Chain on mainnet, users holding assets on  EVM chains can exchange them for corresponding assets on Findora on a 1:1 basis. Rialto also allows redemption of the exchanged assets back to the original chain at any time.
</p>
</details>

<details>
<summary>7. How does Rialto work?</summary>
<p>
At a high level, Rialto connects two chains, a source chain, and a destination chain through relayers. Essentially, tokens are locked by the bridge’s smart contracts on the source chain and the equivalent token is minted by smart contracts on the destination chain. Smart contracts on the source and destination chains handle the heavy lifting involved with communication, with the relayer only handling the message sent between the chains. When the request hits the destination chain, then the equivalent value of the coins is minted and they’re ready for use.
</p>
</details>

<details>
<summary>8. What types of assets can be bridged using Rialto?</summary>
<p>
ERC-20 and ERC-721 tokens; the most popular tokens are generally supported (i.e. USDT, USDC, WETH, WBTC, etc.)
As the list of tokens supported is periodically updated, go to our docs to see the current list of support tokens: https://github.com/Cavocada/chainbridge-tools/wiki/Token-Contract-Addresses 
</p>
</details>

<details>
<summary>9. What happens to my original tokens if I sell the bridged tokens?
</summary>
<p>
Once you use Rialto to transfer your original tokens from other chains to Findora, the original tokens get stored and locked in the Rialto contracts on the source blockchain: you do not own those tokens on the source chain anymore (they will be controlled by the bridge’s smart contract). On the destination blockchain side, you now own the same amount of tokens (which get newly minted on the destination chain by the bridge smart contract).
</p>
</details>


<details>
<summary>10. Can I bridge as many tokens as I want, or is there a limit?
</summary>
<p>
There is no limit on the number of tokens that can be bridged to Findora.
</p>
</details>


<details>
<summary>11. Are bridged tokens transferable?
</summary>
<p>
Yes. You can transfer the bridged tokens to other users and they can even redeem them back to their source chain’s accounts. This is possible because when you lock your token, it gets pooled into a bridge smart contract from which any redeem request can be serviced without tying the locked tokens and redemption to a specific user account.
</p>
</details>

<details>
<summary>12. What tokens are supported by Rialto?
</summary>
<p>
For Ethereum bridging: FRA, USDT, USDC, WBTC, WETH
For Binance Smart Chain bridging: ETH, WBNB, USDT, USDC,BUSD, BTCB
As the list of tokens supported is periodically updated, go to our docs to see the current list of support tokens: https://github.com/Cavocada/chainbridge-tools/wiki/Token-Contract-Addresses 
</p>
</details>

<details>
<summary>13. Is the Rialto bridge audited?
</summary>
<p>
Yes. Here is the link to the [chainbridge audit report](https://consensys.net/diligence/audits/private/adash47d-chainbridge/). Rialto Bridge is also audited by Hashcloack.
</p>
</details>


<details>
<summary>14. I'm a developer and want to add my token to the bridge
</summary>
<p>
You can submit the listing request from this form: https://forms.gle/gHCbLaoSWhKGqG1r8 
</p>
</details>

