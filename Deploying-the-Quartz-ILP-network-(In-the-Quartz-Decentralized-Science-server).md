We will explain how to deploy the Quartz-specific ILP network in the server. This process is an adaptation of the one explained in ["Local ILP testnet using Quartz Token"](https://github.com/DecentralizedScience/Quartz-token/wiki/Local-ILP-testnet-using-Quartz-Token). In particular, instructions to install docker packages and set up the ethereum testnet should be followed. Remember to use the **[mnemonics](https://github.com/itinance/mnemonics)**, passwords and private keys (that you can obtain after initializing truffle with `truffle develop`) different from the examples, as we did in the actual installation. 

This ILP network has only one node (the Quartz node) that connects to an Ethereum testnet and operates with both Ethereum and QTZ.

## Download docker images
> This only has to be done **the first time** everything is set up.

```
docker pull interledgerrs/ilp-node
docker pull interledgerrs/ilp-cli
docker pull interledgerrs/ilp-settlement-ethereum
docker pull trufflesuite/ganache-cli
docker pull interledgerjs/settlement-xrp
docker pull redis
```


## Deploy the Quartz token
> This only has to be done *the first time** everything is set up.

First, clone the repository to get the code for the coin:

```
git clone https://github.com/DecentralizedScience/Quartz-token.git
```

Open the coin directory and install:

```
cd quartz-coin
npm install
```

Then, compile and migrate the contracts:

```
truffle compile
truffle migrate --network docker
```

You can check if everything has been properly initialized via the truffle console:

```
truffle console --network docker
```

(For more information on how to check if the contracts have been correctly deployed read the corresponding section in ["Local ILP testnet using Quartz Token"](https://github.com/DecentralizedScience/Quartz-token/wiki/Local-ILP-testnet-using-Quartz-Token).


## Set up the environment
We initialize the docker network, the Redis container and the local Ethereum testnet:

```
docker network create --subnet=192.168.128.0/24 local-ilp

docker run -d \
  --name redis \
  --restart=always \
  --network local-ilp \
  --ip 192.168.128.111 \
  redis

docker run -d \
  --name ethereum-testnet \
  --restart=always \
  --network local-ilp \
  --ip 192.168.128.2 \
  trufflesuite/ganache-cli \
  -m "abstract vacuum mammal awkward pudding scene penalty purchase dinner depart evoke puzzle" \
  -i 1  
```


## Start the ILP node
In this case, the network will only have one node (the Quartz node). There are a couple considerations that have to be made:
 - The `token_address` is the address of the `ERC20Quartz` contract.
 - The ip's of the nodes are fixed, based on the ip of the local ethereum testnet (this initial ip can be checked from the console of the docker where the network is running). In this case, the ip of the network was set manually.
 - The asset scale is fixed to 9.
 - The exchange rate is provided by the API, so the parameter exchange_rate.provider is deleted.

```
docker run -d \
  --name quartz-qtz \
  --restart=always \
  --network local-ilp \
  -e "RUST_LOG=interledger=trace" \
  --ip 192.168.128.5 \
  interledgerrs/ilp-settlement-ethereum \
  --private_key 380eb0f3d505f087e438eca80bc4df9a7faa24f868e69fc0440261a0fc0567dc \
  --confirmations 0 \
  --poll_frequency 1000 \
  --ethereum_url http://ethereum-testnet:8545 \
  --token_address 0x770bC1820890415bB14a3B8f992c19caA74906aD \
  --connector_url http://quartz-node:7771 \
  --redis_url redis://redis:6379/2 \
  --asset_scale 9 \
  --settlement_api_bind_address 0.0.0.0:3000 

docker run -d \
  --name quartz-eth \
  --restart=always \
  --network local-ilp \
  -e "RUST_LOG=interledger=trace" \
  --ip 192.168.128.6 \
  interledgerrs/ilp-settlement-ethereum \
  --private_key cc96601bc52293b53c4736a12af9130abf347669b3813f9ec4cafdf6991b087e \
  --confirmations 0 \
  --poll_frequency 1000 \
  --ethereum_url http://ethereum-testnet:8545 \
  --connector_url http://quartz-node:7771 \
  --redis_url redis://redis:6379/2 \
  --asset_scale 9 \
  --settlement_api_bind_address 0.0.0.0:3000 

docker run -d \
  --name quartz-node \
  --restart=always \
  --network local-ilp \
  -e "RUST_LOG=interledger=trace" \
  --ip 192.168.128.7 \
  interledgerrs/ilp-node \
  --ilp_address example.quartz \
  --secret_seed 1604966725982139900555208458637022875563691455429373719368053354 \
  --admin_auth_token hi_quartz \
  --redis_url redis://redis:6379/4 \
  --http_bind_address 0.0.0.0:7770 \
  --settlement_api_bind_address 0.0.0.0:7771 
```

This nodes are, respectively, the QTZ settlement engine, the Ethereum settlement engine and the Quartz node.

Next, change the exchange rates for the new coin using the API:

```
curl -X PUT "http://192.168.128.7:7770/rates" -H "Authorization: Bearer hi_quartz" -H  "accept: application/json" -H  "Content-Type: application/json" -d "{\"QTZ\":1.00,\"ETH\":0.00026}"
```

After that, create the accounts (ideally, this will be automated for new accounts in the future). Also here, a couple considerations have to be taken:
 - Although the node supports accounts that operate in `ETH`, in this example two accounts that use `QTZ` will be created. New accounts using either `ETH` or `QTZ` can be created, remembering to set the correct `asset-code` in each case.
 - The asset scale is 9 in this case

```
alias     quartz-cli="docker run --rm --network local-ilp interledgerrs/ilp-cli --node http://quartz-node:7770"

quartz-cli accounts create acc1 \
  --auth hi_quartz \
  --ilp-address example.quartz \
  --asset-code QTZ \
  --asset-scale 9 \
  --ilp-over-http-incoming-token acc1_password

quartz-cli accounts create acc2 \
  --auth hi_quartz \
  --ilp-address example.quartz \
  --asset-code QTZ \
  --asset-scale 9 \
  --ilp-over-http-incoming-token acc2_password
```


## Perform a payment
Send a certain amount of tokens from acc1 to acc2

```
quartz-cli pay acc1 \
  --auth acc1_password \
  --amount 20 \
  --to http://quartz-node:7770/accounts/acc2/spsp
```

You can also send the money by making a POST petition to the corresponding URL, manually. It would be as follows:
```
curl -X POST "http://192.168.128.7:7770/accounts/acc1/payments" -H "Authorization: Bearer acc1_password" -H  "accept: application/json" -H  "Content-Type: application/json" -d "{\"receiver\":\"http://192.168.128.7:7770/accounts/acc2/spsp\",\"source_amount\":20}"
```


## Delete the nodes and start over
### Only deleting the nodes, but keeping the network

Delete the accounts:

```
quartz-cli accounts delete acc1 --auth hi_quartz
quartz-cli accounts delete acc2 --auth hi_quartz
```

Remove the dockers:

```
docker stop quartz-qtz quartz-eth quartz-node
docker rm quartz-qtz quartz-eth quartz-node
```

### Remove everything

```
docker stop redis ethereum-testnet quartz-qtz quartz-eth quartz-node
docker rm redis ethereum-testnet quartz-qtz quartz-eth quartz-node
docker network rm local-ilp
```