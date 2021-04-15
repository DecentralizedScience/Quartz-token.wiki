The server in `ILP_server/transaction_server.js` accepts petitions to send a certain amount of Quartz from a given account to another. It is assumed that all the accounts that send the money are in the same host.

## Set up the environment
To start using the server, there has to be an ILP network running. The sender and the receiver accounts have to exist withing said network.

As a test, we will use the local ILP docker network we deployed in previous local tests. See [Local ILP Testnet using  Quartz Token](https://github.com/DecentralizedScience/Quartz-token/wiki/Local-ILP-testnet-using-Quartz-Token).

## Configure the server
Copy the file `serverConfig.json.example` into a new file `serverConfig.json` and change the host and the port where the accounts that send the money are going to be.

As previously explained, it is assumed that the server will be managing transactions coming from accounts in a particular host, although the receivers could be anywhere.

For the test with the docker network, the hostname and port are:
```
{
    "hostname": "192.168.128.4",
    "port": 7770
}
```

## Run the server
Before running the server, the ILP network has to be up and running. [Here](https://github.com/DecentralizedScience/Quartz-token/wiki/Local-ILP-testnet-using-Quartz-Token) is how to deploy the docker network for testing.

Once that is managed, simply do
```
cd ILP_server
node transaction_server.js
```

## Perform a transaction
The server expects the sender, the receiver and the amount of Quartz to send as parameters. It also needs the authorization-token of the sender, and expects it as a header.

Taking this into account, to perform the transaction do a `curl` petition as follows:
```
curl "http://localhost:8080/?from=<sender-account>&to=<receiver-payment-pointer>&amount=<amount>" -H "Authorization: Bearer <sender-auth-token>"
```

For instance, to send **20 QTZ** from **Alice** to **Charlie** in the docker network, the petition would be:
```
curl "http://localhost:8080/?from=alice&to=http://charlie-node:7770/accounts/charlie/spsp&amount=20" -H "Authorization: Bearer alice_password"
```
