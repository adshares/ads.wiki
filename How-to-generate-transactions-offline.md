## Abstract

The ADS block chain allows users to prepare transactions and execute them later.
The aim of this article is to show how to sign a transaction and execute it later without the secret key.
This flow is widely used by exchanges, because secret key does not have to be transferred anywhere (even through safe channels).

## Requirements

### Wallet program `ads`

Creating transaction requires the ADS wallet program `ads`.
Below are excerpts from the ADS documentation.
Installation and usage are described in details on [ADS project page].

#### Installation

Binary version of `ads` can be installed from official _Adshares PPA_.
```
sudo add-apt-repository ppa:adshares/releases -y
sudo apt-get update
sudo apt-get install ads
```

#### Usage

Run `ads -h` to get the list of command line options and config file parameters.
While all options can be written in command line, it is suggested to create `settings.cfg` file to store `address`, `host`, `port`, and `secret`.
Below is sample content of `settings.cfg` file.
```
port=6511
host=127.0.0.1
address=0001-00000000-XXXX
secret=0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF0123456789ABCDEF
```
Above file should be placed in `ads` working directory.
By default working directory is `$HOME/.ads`, but it can be changed with `--work-dir` [`-w`] option.

`ads` support commands in JSON format.
The simplest command `get_me` does not need any parameters.
You can run `ads` and then type `{"run":"get_me"}`.
Below is presented more convenient usage with stdout pipe.
```
echo '{"run":"get_me"}' | ads
```

### Blockchain network account

ADS account will be treat as transaction issuer and will be charged for executing transaction.

#### Address

Address is needed to indicate transaction's sender.
Every account has unique address assigned during creation.

#### Secret key, msid, hash

Secret key, msid, and hash are required to sign transaction.
**Secret key** is private and should not be revealed to anyone. 
**Msid** is number of account's transactions.
**Hash** is hash of last transaction.
Both msid and hash are public.
They are changing after each transaction.
They can be read from:
- [block explorer]: node -> account -> account details
- response of `get_account` function (https://github.com/adshares/ads/wiki/ADS-API#get_account)
- previous transaction


#### IP address and port of node

Node's IP address and port must be known to connect to the network and send transaction.

## Transaction signing

Each transaction must be signed before executing.
Usually sign and execute operations are done together, but this article describes different approach as mentioned in abstract.

Assume that money transfer of 120 ADS should be sent to account 0002-00000001-659C.
Transfer can be written as `send_one` transaction. All transaction types are listed on [ADS-API] page.
```
{"run":"send_one", "amount":"120", "address":"0002-00000001-659C"}
```

Option `is-dry-run=1` should be used to get transaction signature without executing it.
Also `msid` and `hash` should be provided.
Following command assumes that secret key is stored in `settings.cfg` file inside working directory, so it does not need to provided explicitly.
```
echo '{"run":"send_one", "amount":"120", "address":"0002-00000001-659C"}' | ads --dry-run=1 --msid=1 --hash=81900B3D4A4470946CE6A183BE20B4B8D620CF0E99C94EB06841713F008783E9
```
Below is the response.
```
{
    "current_block_time": "1537351648",
    "previous_block_time": "1537351616",
    "tx": {
        "data": "0401000100000001000000F71FA25B02000100000000C0BCF7E90A00000000000000000000000000000000000000000000000000000000000000000000",
        "signature": "1B0F7D6F0C10EF77B25827D27735FFB1D77D2372CC87D2AA385E376B6B780BC7B761DF9B58502807910BD20F5D117FD530E4760FC99B811AEA81F84BE733F50E",
        "time": "1537351671",
        "account_msid": "1",
        "account_hashin": "81900B3D4A4470946CE6A183BE20B4B8D620CF0E99C94EB06841713F008783E9",
        "account_hashout": "210CF7BE22C38E11E7828C52E58E21D20CDBC80F8BC3FE2D44BA74260568D835",
        "deduct": "120.12000000000",
        "fee": "0.12000000000"
    }
}
```

To send transaction `tx.data` and `tx.signature` are needed.
The `tx.data` is transaction data encoded as hexadecimal string.
Length of this string varies between transactions.
If You want to prepare next transaction, increment `msid` and use `tx.account_hashout` as `hash`.

## Transaction send

Send transaction without secret key using encoded transaction data and signature. To connect to node only node's IP address and port are needed. Command below does not declare them explicitly, because they are stored in `settings.cfg` file.
```
echo '{"run":"send_again", "data":"0401000100000001000000F71FA25B02000100000000C0BCF7E90A00000000000000000000000000000000000000000000000000000000000000000000", "signature":"1B0F7D6F0C10EF77B25827D27735FFB1D77D2372CC87D2AA385E376B6B780BC7B761DF9B58502807910BD20F5D117FD530E4760FC99B811AEA81F84BE733F50E"}' | ads
```
Below is the response.
```
{
    "current_block_time": "1537353728",
    "previous_block_time": "1537353696",
    "tx": {
        "data": "0401000100000001000000F71FA25B02000100000000C0BCF7E90A00000000000000000000000000000000000000000000000000000000000000000000",
        "signature": "1B0F7D6F0C10EF77B25827D27735FFB1D77D2372CC87D2AA385E376B6B780BC7B761DF9B58502807910BD20F5D117FD530E4760FC99B811AEA81F84BE733F50E",
        "time": "1537351671",
        "deduct": "120.12000000000",
        "fee": "0.12000000000",
        "node_msid": "174",
        "node_mpos": "1",
        "id": "0001:000000AE:0001"
    },
    "account": {
        "address": "0001-00000001-8B4E",
        "node": "1",
        "id": "1",
        "msid": "2",
        "time": "1537351671",
        "date": "2018-09-19 12:07:51",
        "status": "0",
        "paired_node": "0",
        "paired_id": "0",
        "local_change": "1537353728",
        "remote_change": "1537342208",
        "balance": "2153113.52866666666",
        "public_key": "6431A8580B014DA2420FF32842B0BA3CAB3B77F01D1150E5A0D34743F243B778",
        "hash": "210CF7BE22C38E11E7828C52E58E21D20CDBC80F8BC3FE2D44BA74260568D835"
    }
}
```
Please, note that `tx.data` and `tx.signature` are the same as given, `account.msid` and `account.hash` are the same as read from _dry-run_ response.

[ADS project page]: https://github.com/adshares/ads
[ADS-API]: https://github.com/adshares/ads/wiki/ADS-API#methods
[block explorer]: https://operator.adshares.net/blockexplorer
