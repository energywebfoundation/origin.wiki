# Docker Deployment

## Prerequisites 

Machine should have at least following resources available:
- 30 GB disk space
- 4GB RAM
- 2 cores CPU

_Currently this corresponds to AWS `t2.medium` instance._


***


Please make sure you have installed:
- Git
- Python 2
- NodeJS 10, NPM
- Yarn
- Docker
- Docker Compose

To use UI you also need [MetaMask](https://metamask.io) installed.

*On Ubuntu you can install Docker using: `sudo snap install docker` and then `sudo chmod 666 /var/run/docker.sock`.*

## Clone and install the repository

```
git clone https://github.com/energywebfoundation/ewf-monorepo.git
yarn
yarn build
```

## 1. Backend

```
yarn run:backend
```

From now on API should be running on following address: **HOST:3030**

*where **HOST** is for example `http://localhost` or `http://<yourdomain.com>`, or some other address of your machine.*

## 2. Demo - contracts deployment

Make sure to set backend API URL in demo. Edit **src/config.ts**:

```
export const CONFIG = {
    API_BASE_URL: 'HOST:3030'
};
```

Make sure to replace `HOST` value with your machine address.

Then, make sure to set correct RPC. For example, if you want to deploy contracts to Volta (recommended), edit **connection-config.json** and change `develop.web3` property to be:

```
https://volta-rpc.energyweb.org
```

At the end the file should look like this:
```
{
    "develop": {
        "web3": "https://volta-rpc.energyweb.org",
        "deployKey": "d9066ff9f753a1898709b568119055660a77d9aae4d7a4ad677b8fb3d2a571e5"
    }
}
```

Deploy contracts:
```
yarn run:demo
```

Please make sure to get `OriginContractLookup` address produced by `docker-compose run demo npm run start` command. We will need this address to run frontend.

## 3. Frontend

Modify `API_BASE_URL` in **.env.prod** to be your backend API address. For example the line should look like:

```
API_BASE_URL="HOST:3030"
```

*Remember to replace **HOST** with your machine address.*

After changing files make sure to rebuild the project:

```
yarn build
```

Run frontend:
```
docker-compose down -v
docker-compose up -d --build
```

Now you should be able to access frontend on URL: **HOST**

## Test everything together

Having frontend deployed and `OriginContractLookup` address from deploying demo we need to combine these two together.

First, **make sure you have correct RPC set in MetaMask**. For example, if you deployed contracts to Volta, in MetaMask add and use RPC: `https://volta-rpc.energyweb.org`.

Now, in your browser open following URL: **HOST/ORIGIN_CONTRACT_LOOKUP_ADDRESS**.

*where **HOST** is your machine address and **ORIGIN_CONTRACT_LOOKUP_ADDRESS** is address you have from deploying demo*

Final URL you access should look like this: `http://<yourdomain.com>/0x3AF7D443E6C68d2c6bde2DdE11820137Ce1377Ed`.

In this case:
- *HOST* is: `http://<yourdomain.com>`
- *ORIGIN_CONTRACT_LOOKUP_ADDRESS* is: `0x3AF7D443E6C68d2c6bde2DdE11820137Ce1377Ed`

## Remark on updating Docker containers

If you have already started docker container and then modify `src` files of any package then you might need to rebuild them and recreate Docker volumes to have updated docker container. In this case run:

```
yarn build
docker-compose down -v
docker-compose build
```

before running `docker-compose up` command.