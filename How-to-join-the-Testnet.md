## The Testnet 

The Testnet is Adshares' testing environment.
It is a place where all applications will be deployed before production phase.
Adshares' intention is to run production ready code in Testnet and make it available to all interested parties including advertisers, publishers, master node operators, and exchanges who wish to trial the Adshares’ solutions.
Everyone is invited to participate. 
 

### Testnet comparison with production environment 

Although applications in Testnet are ready for production deployment, this environment cannot be used for commercial purposes.
Stability (thus security) of Testnet is lower.
Adshares does not assure continuity of services.
It is possible that Testnet will be restarted from scratch and some data will be lost. 

It is highly discouraged to use the same credentials (secret keys) in Testnet and in production environment. 


### Test network structure 

Currently there are five ADS blockchain nodes.
The next chapter describes how to join blockchain network.
Standard [ads client] can used to connect.
It is important to use host from the Testnet.

In table below are listed initial nodes.

|nodeId|host|port|operator address
|---|---|---|---|
|0001|t01.e11.click|6511|http://operator1.e11.click/|
|0002|t02.e11.click|6511|http://operator2.e11.click/|
|0003|t03.e11.click|6511|http://operator3.e11.click/|
|0004|t04.e11.click|6511|http://operator4.e11.click/|
|0005|t05.e11.click|6511|http://operator5.e11.click/|

[Block explorer]( https://operator1.e11.click/blockexplorer) for TestNet is also available.

## Create account

Account in ADS Testnet can be created automatically using [Twitter](https://twitter.com). Simply, tweet a message containing hashtag [#adsTestNet](https://twitter.com/hashtag/adsTestnet), Your public key (PK), and signature (SG). Don’t forget to mention [@adsharesNet](https://twitter.com/adsharesNet).

Below is the sample tweet.
```
@adsharesNet create account in #adsTestnet
PK: 860BB97F2E355C094CEFB63A7A1245C3D3073E535087FBACEF573C6EC48E17A9
SG: BE3B9AB24AEDC0B7DB99DB32CF62FDC1E6F19829401DAA74156A341B80F9406F369EC87690466C08924811ECE19752A18FA59D93B1364C67C5D76E2CE6942500
```
In a few minutes You should receive response with Your new account address, host, and port of master node. From this moment You can use them with Your secret key (SK) to connect to the test network using [ads client]. Your account will have sufficient amount of 1024 ADS to perform tests. Three accounts per user can be created at most.


[ads client]: https://github.com/adshares/ads