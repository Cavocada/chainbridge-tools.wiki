## Overview
Rialto is a bridge application that provides connectivity between two EVM-compatible chains. It achieves this by providing event relaying across chains.

## How a bridge functions

Using BUSD <-> BUSD.b (Incoming Bridge) as an example

1. Rialto deploys a locking contract on BSC, and a minting contract on FRA EVM
2. User approves locking Smart contract on BSC - Uses pays gas in BNB (BSC)
3. User deposits to locking smart contract - User pays gas in BNB (BSC)
4. Relayers relay locking event and Vote to mint Busd.b - Relayers pay in FRA (funded by operators)
5. Busd.b is minted and trasfered to recipent. The recipient's address is part of the event relayed.

## Why we need a refund mechanism

1. A user has to pay gas twice in step 1 and step 2 above, in the source chain. Although the value of the gas usage might not be much in terms of USD for chains like BSC, this amount can be substantial for the Ethereum network.  
2. Provide a user with FRA tokens, as soon as they bring their tokens to our chain. Obtaining this might be difficult for users since they would have to buy it from exchanges like gate.io.
3. The refund mechanism is required only for Incoming chains. We do not need one for outgoing as tx at the moment since FRA fees are currently very low.


## Refund Mechanism

The main idea is to refund the users in FRA equivalent for what they spend in the source chain. Example: If a user spends 1 BNB in gas (hypothetical). We refund 1 BNB = $640 i.e $640/$0.04 FRA = 16,000 FRA

Note

1. A calculation like this might benefit from using an oracle price feed, but we can also do this calculation off-chain.
2. The gas usage for Approve and Deposit transactions is almost constant.
3. Although the gas price might vary, we can account for that by keeping this distribution value easily configurable.  
4. Integrating with a price feed oracle will be a bigger developemt effort and would definitly delay the launch a little bit.