#### UTxO level publishing

##### Reference inputs and oracle data sharing

Cardano provides a way to "use" UTxO in a transaction without consuming it. It is enough to add such a UTxO to the reference input set of a transaction. Through this mechanism cross smart contract communication and data sharing is possible. It does not involve direct interaction with the smart contract which possibly sits at the referenced UTxO level - this script is not executed when an input is referenced. On the other hand validators involved in the transaction which references a particular input can inspect it - read its datum, value or check the output address without consuming the other contract input.

This mechanism is used by existing oracle provides on Cardano and enables access to a published data point. Data points are usually approved using an oracle signature under a data point structure and this tuple is included in a UTxO.

In the subsequent diagrams transactions are depicted using rounded boxes and UTxOs details are presented in rectangles.

> **TODO**: check/consult this point with the Cardano oracles protocols.

<img src="./diagrams/utxo-data-publishing.svg" alt="Data Publishing Using Reference Inputs" style="width: 55%" />

As discussed previously data point is visible on the chain as long as the UTxO is not consumed. There seem to be no cross oracle standard regarding those aspects of the protocols. Signed data points provide a bit more flexibility as they separate publisher from the data provider and possibly can be republish by anybody on the chain.
Of course the described publishing strategy on its own does not directly provide a way to enforce payment in exchange for the access to the information. In many cases publishing is driven by an up front payment through off-chain channels and is specific to the oracle provider. Some oracles also publish some data for free rather regularly.

##### Marlowe Based Data Publishing

Let's look at the UTxO level overview of the Marlowe data publishing process. Marlowe extends the above flow with a preliminary data point request and immediate reward payout for the oracle. It can optionally include enforced delay on the contract level to also become a data feed for some other consumers. So we have at least two transactions - one which creates a Marlowe output with a request (missing from the diagram) and another one executed by oracle in which data point is provided.

<img src="./diagrams/utxo-marlowe-data-publishing.svg" alt="Data Publishing Using Reference Inputs" style="width: 60%" />

At the end the data are exposed to the consumers through the datum in similar fashion to the publishing feeds but they won't include any extra signature so authenticity of the data has to be proven using some other means which we shortly discuss below. The exact format of the data stored in the Marlowe datum is described in the relevant Appendix section.
