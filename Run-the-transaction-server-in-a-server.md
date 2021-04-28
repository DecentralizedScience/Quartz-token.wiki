The process for running the transaction server in a server is pretty much the same as the one described in the wiki entry ["Performing transactions via the server"](https://github.com/DecentralizedScience/Quartz-token/wiki/Performing-transactions-via-the-server) for running it locally. It is just necessary to take a couple of considerations.

## Requisites
To install and run this application in the server you will need:
* [git](https://git-scm.com/) (to clone the repository)
* [node](https://nodejs.org) and [npm](https://www.npmjs.com/)
* A text editor, such as [nano](https://www.nano-editor.org/)
* [Docker](https://www.docker.com/) and the [Docker engine](https://docs.docker.com/engine/install/)
* [Truffle](https://www.trufflesuite.com/)

For instance, in a CentOS server:
```
sudo dnf install git -y

curl -sL https://rpm.nodesource.com/setup_10.x | sudo bash -
sudo yum install nodejs

sudo yum install nano

sudo yum install -y yum-utils
sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce docker-ce-cli containerd.io

sudo snap install truffle --beta
```

In order to install some of this software, you may need to install [Snap](https://snapcraft.io/):
```
sudo yum install epel-release
sudo yum install snapd
sudo systemctl enable --now snapd.socket
sudo ln -s /var/lib/snapd/snap /snap
```


### Regarding the Docker instalation
As stated in the previous section, you have to install Docker:
```
sudo yum install -y yum-utils

sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
```

As well as the Docker engine:
```
sudo yum install docker-ce docker-ce-cli containerd.io
```

After these steps, Docker will be installed in the server, but it can only be run by the superuser. In order to allow your user to run docker without the need of constantly using `sudo`, you need to add your user to the Docker group:
```
sudo groupadd docker
sudo usermod -aG docker $USER
```
where `$USER` is your username.

In order to make this change effective, you might have to log out the server and then log in again.


## How to run this repo
First, clone the repository. Then, enter the directory and install the dependencies inside the subdirectory `quartz-coin`:
```
cd Quartz-token/quartz-coin
npm install
```

### Set up the environment
To start using the server, there has to be an ILP network running. The sender and the receiver accounts have to exist withing said network.

As a test, we will use the local ILP docker network we deployed in previous local tests. See [Local ILP Testnet using Quartz Token](https://github.com/DecentralizedScience/Quartz-token/wiki/Local-ILP-testnet-using-Quartz-Token).

### Configure the server
Copy the file `serverConfig.json.example` into a new file `serverConfig.json` and change the host and the port where the accounts that send the money are going to be.

As previously explained, it is assumed that the server will be managing transactions coming from accounts in a particular host, although the receivers could be anywhere.

For the test with the docker network, the hostname and port are:
```
{
    "hostname": "192.168.128.4",
    "port": 7770
}
```

### Run the server
Before running the server, the ILP network has to be up and running. [Here](https://github.com/DecentralizedScience/Quartz-token/wiki/Local-ILP-testnet-using-Quartz-Token) is how to deploy the docker network for testing.

Once that is managed, simply do
```
cd ILP_server
node transaction_server.js
```

### Perform a transaction
Now that the web server is running on a server, the petitions for the transactions can be made from any machine, as long as the IP of the server is known.

The server expects the sender, the receiver and the amount of Quartz to send as parameters. It also needs the authorization-token of the sender, and expects it as a header.

Taking this into account, to perform the transaction do a curl petition as follows:
```
curl "http://<server-ip>:8080/?from=<sender-account>&to=<receiver-payment-pointer>&amount=<amount>" -H "Authorization: Bearer <sender-auth-token>"
```
Where <server-ip> has to be replaced with the server's IP address.

For instance, to send 20 QTZ from Alice to Charlie in the docker network, the petition would be:
```
curl "http://<server-ip>:8080/?from=alice&to=http://charlie-node:7770/accounts/charlie/spsp&amount=20" -H "Authorization: Bearer alice_password"
```