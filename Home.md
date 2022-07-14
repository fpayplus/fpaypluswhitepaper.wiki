FPAYCOIN
A decentralised oracle network on TRON 14 July 2022 (v1.0)


Abstract.	Smart contract is one of the most important parts of moder n blockchains. Smart contracts are deployed on blockchains, triggered automatically and cannot be modified after deployed. These characteri stics make smart contracts the best solution for traditional digital contracts. However, smart contracts cannot communicate with data outs ide the blockchains. Based on this problem, we propose a solution to this.

The solution is called an oracle. An oracle connects the off-chain wo rld with smart contracts. Differ from most existing oracles, Fpaycoin is a decentralised oracle network, which provides more secure service s than the normal ones.

This paper details the on-chain components for smart contracts connec ting with the off-chain world and the underlying modules of Fpaycoin nodes. Probable optimisations are also included in this paper, which illustrates the directions for Fpaycoin in the future.










[Contents](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark0)
Contents	2
[Introduction](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark1)	3
[Fpaycoin System Overview](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark2)	4
[On-chain](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark3)	4
[Oracle Selection](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark4)	5
[Data Aggregation](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark5)	5
[Off-chain](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark6)	5
[Fpaycoin Core](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark7)	5
[External Adapters](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark8)	6
[Subtask Schemas](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark9)	6
[Fpaycoin workflow](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark10)	6
[An ideally secure oracle](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark11)	7
[Data Aggregation and Security](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark12)	8
[Data Source](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark13)	8
[Oracle Node](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark14)	8
[Contract-upgrade service](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark15)	9
[FPC token usage](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark16)	10
[Roadmap and Future Plan](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark17)	10
[Validation system](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark18)	10
[Reputation system](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark19)	11
[Certification Service](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark20)	12
[Conclusion](https://github.com/fpayplus/fpaypluswhitepaper/wiki/_new#_bookmark21)	12




Introduction
Smart contracts are applications deployed and executed on decentralis ed systems. Any changes cannot be made once a smart contract is deplo yed on a blockchain. Smart contracts are more secure compared with tr aditional contracts, as anyone(including the author) has the same aut hority. Smart contracts are automatically executed when they meet the requirements; all parties of the contracts can reach an agreement wit hout trust.

Smart contracts cannot obtain the off-chain data themselves, such as API data. This is caused by the consensus mechanism of the blockchai n, and we propose an oracle network, Fpaycoin, to solve this problem.

Fpaycoin is a decentralised oracle network. Decentralisation reduces the needs of trust among parties of the contracts, and Fpaycoin ensur es the security of the entire procedure of smart contracts execution, including obtaining data from off-chain sources. This is the prerequi site of connecting smart contracts to the real world and taking the p lace of traditional digital contracts.

To apply smart contracts to a wider range of scenarios, the accuracy of the input/output data is required. Example data requirement of sma rt contracts can be as folloFPCg:

-Securities smart contracts such as bonds, interest rate derivat ives, and many others will require access to APIs reporting mar ket prices and market reference data, e.g. interest rates.

-Insurance smart contracts will need data feeds about IoT data r elated to the insurable event in question, e.g.: was the wareho use’s magnetic door locked at the time of the breach, was the

company’s firewall online or did the flight you had insurance
for arriving on time.

-Trade finance smart contracts will need GPS data about shipment s, data from supply chain ERP systems, and customs data about t he goods being shipped to confirm the fulfilment of contractual obligations.

Payment messages usually should be passed to off-chain institutions (e.g. the bank system). Fpaycoin can output data securely to off-chai n systems, which implements the connection to the real world and ensu re the temper-proof of smart contracts.



Fpaycoin System Overview
Fpaycoin aims to link the on-chain and off-chain worlds. Fpaycoin is initially deployed on the TRON network and will support other blockch ain networks.

We develop Fpaycoin with the modularisation concept. It will be easy for us to apply optimizations in the future.


On-chain
Data requests initiated by smart contracts are called requesting cont racts and denote by USER-SC. The on-chain interface Fpaycoin interact s with requesting contracts is itself a smart contract which is denot ed by Fpaycoin-SC.

Fpaycoin has an on-chain module called aggregator contract. Users cho ose nodes and services from a front-end page for the aggregator contr act, and then it will calculate the final result for requesting contr acts.

Oracle Selection
Oracle services purchasers evaluate their specific requirements, then select nodes and services from the list page. Nodes related data is a vailable in the list for consumers to choose appropriate nodes and se rvices.

We have also considered manual matching is not possible for all situa tions. In the future, we will design an automated matching mechanism to meet more needs.


Data Aggregation
An aggregator contract collects results from all specified nodes and calculates a result. This result is finally sent to USER-SC.

There is not a universal aggregator contract, for every demand can be different(e.g. return type). Fpaycoin will include a standard(i.e. a template) for users to customise their contracts.



Off-chain
The off-chain component of Fpaycoin is the oracle node. Nodes obtain off-chain data separately and finally calculate a single result in th e aggregator contract. The folloFPCg of this paper elaborates on how to aggregate the several responses and return it to USER-SC. The FPCk Link nodes are powered by the standard open-source core implementatio n, which handles standard blockchain interactions, scheduling, and co nnecting with common external resources.


Fpaycoin Core
The core software of a node is responsible for interacting with the b lockchain, assignment scheduling and work balancing. Work done by FPC kLink is called an assignment. Every assignment can be divided into s

ubtasks. Each subtask passes its result to the next subtask; they run tandemly to get the final result.

Fpaycoin has several built-in subtasks, including HTTP requests, JSON parsing and conversion to various blockchain formats.


External Adapters
Users can customise subtasks within an external adapter. Adapters are external services with a minimal REST API. By adding an intermediate API in front of the program, programs in any programming language can be easily implemented.


Subtask Schemas
With the application of Fpaycoin becoming wider, there can be many op en-source adapters. Any community members can review the code of adap ters. It is an essential task to keep the compatibility between adapt ers because there can be various adapters made by the community.

Fpaycoin specifies the standard of input/output and formatting.


Fpaycoin workflow


-USER-SC makes an on-chain request
-Fpaycoin-SC logs an event for the oracles
-Fpaycoin core picks up the event and routes the assignment to a n adapter
-Fpaycoin adapter performs a request to an external API
-Fpaycoin adapter processes the response and passes it back to t he core
-Fpaycoin core reports the data to Fpaycoin-SC
-Fpaycoin-SC aggregates responses and gives them back as a singl e response to USER-SC.

An ideally secure oracle
An instructive, principled way to reason about oracle security stems from the folloFPCg thought experiment. Assuming there is a trusted th ird party that can always perform instructions honestly, the oracle r uns by it is called an idea oracle. The idea oracle obtains data from a trustful data source, to keep secure, it will carry out the followi ng tasks:
-Accept request: Ingest from a smart contract USER-SC a request Req = (Src, τ, q) that specifies a target data source Src, tim e or range of times τ, and a query q;
-Obtain data: Send query q to Src at time τ ;
-Return data: On receiving answer a, return a to the smart contr act.

The idea oracle builds a vital bridge between the data source and USE R-SC; it gives accurate data on time.

The requested data is not suitable for the public in many scenarios. The idea oracle will always keep data requests confidential. Requests will be encrypted, and the idea oracle holds the public key.

An idea oracle should always be available, never downtime, and will n ot deny any requests.

However, there is not a 100 trustworthy data source in the world. Th e data has risks of tempering due to many possible reasons(e.g. vulne rability or cheating of the website). Also, there cannot be a perfect third party to run an oracle.

The idea oracle does not exist. What we are trying is to make FPCkLin k closer to it.

Data Aggregation and Security
Fpaycoin proposes two approaches to avoid the appearance of faulty no des: distribution of data sources and oracles.


Data Source
We can obtain data from several different data sources to mitigate th e impact of an abnormal data source. An aggregating function can aggr egate the results into a single output. There can be many ways to do aggregation, such as calculating the weighted average after removing abnormal data.

Data sources may obtain data from each other, and this causes the agg regated result inaccurate. Fpaycoin will concentrate on solving these problems, and report on the independence of data sources.


Oracle Node
Like the blockchain, many nodes form the oracle network. Each node ha s its data source set, which may overlap with the others’. An oracle aggregates data from its data sources and sends the aggregated result to the request. A request may choose several nodes to ensure accurac
y. As faulty nodes may exist, there should be a plan to mitigate the influence.

The simplest approach is aggregating in Fpaycoin-SC. The code is open
-source that can be easily verified. Also, any behaviour of Fpaycoin- SC is on the blockchain, which is completely visible to users. The ag gregating function can be the majority function, averaging, Etc.

This simple approach raises a new problem of freeloading. It’s easy for a cheating node to copy the data from an honest node. Thus, the c heating node will never have to pay the data sources. This may affect the independence of each result.

Therefore, we introduced a mechanism of commit/reveal. Simply put, th e encrypted data will only be decrypted if Fpaycoin-SC receives enoug h results. We believe this can reduce cheating nodes to a certain ext ent.

Due to the high throughput and low transaction fee on the TRON networ k, currently, we do not have to aggregate the result in off-chain env ironments to reduce cost.





Contract-upgrade service
No one can control the actions of smart contracts once deployed; this makes the security of the oracle important. A decentralised exchange can suffer a massive loss if it receives incorrect data from an oracl e. 
 
Fpaycoin proposes a contract-upgrade service for security reasons. Th e service will be run by the organisations who launch Fpaycoin nodes and follow Fpaycoin’s philosophy of decentralised design. 
 
Many smart contract hack events show there remain significant securit y risks. This is precisely the reason for our proposing the contract- upgrade service.

Contract-upgrade service is non-mandatory. Users decide whether to tu rn this on according to their demand.

Contract-upgrade service will deploy a new set of oracle contracts on ce vulnerabilities are discovered. The two versions of contracts will both exist and available to use. With the philosophy of decentralisat ion, there will be a flag for users to control. The flag enables requ esting contracts to select which set of contracts they would like.

Fpaycoin is a decentralised oracle network. The choice of whether to use the new version is left to the user but not the contract develope
r.Also,	we expect that providers will be able to support multiple v ersions of Fpaycoin-SC developed by the community.


FPC token usage
FPC is a TRC-20 token. The Fpaycoin network utilises the FPC token** to pay Fpaycoin Node operators for the retrieval of data from off-cha in data feeds, formatting of data into blockchain readable formats, o ff-chain computation, and uptime guarantees they provide as operator
s.Fpaycoin will power FPC token in many ways.



Roadmap and Future Plan
We’ll concentrate mainly on the direction of improving safety and re
liability.


Validation system
The validation system should monitor on-chain oracle behaviour, provi ding objective performance metric to guide users’ selections. The mo nitor will be in two perspectives:

-Availability: recording oracle failure and responding to querie s.
-Correctness: recording the deviation compared with other oracle nodes.

Fpaycoin-SC can monitor the activities of all oracles. The statistics of availability and correctness will be published on the blockchain.

Reputation system
The reputation system is to record user ratings of oracle service pro viders and nodes.
Reports generated by the validation system can be the primary factor of the reputation. Information other from this can include users’ fa miliarity with oracles’ brands, operating entities, and architecture s.

The reputation system can provide reports obtained by other smart con tracts. We also consider calculating the reputation metrics off-chai n, as there can be massive data to be analyzed.

For a given oracle operator, the reputation system is initially propo sed as supporting the folloFPCg metrics, both at the granularity of s pecific assignment types, and also in general for all types supported by a node:
-Total number of assigned requests: the total number of past req uests, including fulfilled and unfulfilled requests

-Total number of completed requests: the total number of all ful filled requests

-Total number of accepted requests: the number of fulfilled requ ests which finally accepted by the user

-Average time to respond: the average time is calculated based o n complete(not accepted) requests

-Amount of penalty payments: the total amount paid by the servic e provider

The reputation system will encourage oracle service providers to keep higher availability and performance. We hope that the reputation syst em will become a vane for users to choose nodes and services.

Certification Service
The oracle node is exposed to the risk of Sybil attacks. An attacker attempts to dominate the oracle pool by controlling a number of nodes that seem independent. These nodes can provide wrong data in any spec ific time to influence large transactions in high-value contracts.

To reduce the cost, a Sybil attacker can adopt a behaviour called mi rroring, force an oracle node to obtain data from a single data sourc e, and disguise it as it was from multiple sources. Mirroring benefit s an adversary whether or not it chooses to send false data.

The Certification Service supports endorsements based on several feat ures of oracle deployment and behaviour. It would monitor the Validat ion System statistics on oracles and perform post-hoc spot-checking o f on-chain answers—particularly for high-value transactions—comparing them with answers obtained directly from reputable data sources.


In addition to the reputation metrics, automated on-chain and automat ed off-chain systems for fraud detection, the Certification Service i s planned as a means to identify Sybil attacks and other malfeasance that automated on-chain systems cannot.


Conclusion
We introduce the decentralised oracle network Fpaycoin, including its on and off-chain components. We interpret our schemes of security and decentralisation. We also discovered the existing design flaws and gi ve plans for future developments.

Decentralisation is the foundation of the blockchain, and of course, Fpaycoin. We will always adhere to the concept of decentralisation, f urther improve the performance and security of the oracle network.

Fpaycoin is a project that stands on the shoulders of giants. We will always value the community and continue to develop Fpaycoin in an ope n-source manner. We are appreciated for any reviews and suggestions f rom the community. We hope Fpaycoin can promote the development of bl ockchain and smart contracts.