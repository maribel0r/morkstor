#!/bin/bash
set -e

echo "=== Starmark One-Click Installer by GlendaPortal ==="

### CONFIG ###
RPCUSER="user"
RPCPASS="pass"
PORT=7007
DATADIR="$HOME/.starmark"
INSTALLDIR="$HOME/.starmark/node"
COINBASE_ADDR=""
###

mkdir -p $INSTALLDIR
cd $INSTALLDIR

echo "[1/7] Installing dependencies..."
apt update
sudo apt install -y \
  build-essential autotools-dev automake pkg-config \
  libssl-dev libevent-dev libboost-all-dev \
  libdb++-dev libdb-dev git curl jq \
  libgmp-dev vim uthash-dev libzmq3-dev cmake \
  libminiupnpc-dev help2man libcurl4-openssl-dev \
  software-properties-common libjansson-dev bsdmainutils \
  unzip zip libtool


chmod +x autogen.sh
chmod +x depends/config.guess
chmod +x depends/config.sub


echo "[2/7] Cloning Starmark node..."
git clone https://bitbucket.org/starmark-app/starmark.git
cd node

echo "[3/7] Building starmarkd..."
./autogen.sh
./configure
make -j$(nproc)
make install

echo "[4/7] Creating starmark.conf..."
mkdir -p $DATADIR
cat <<EOF > $DATADIR/starmark.conf
server=1
daemon=1
rpcuser=$RPCUSER
rpcpassword=$RPCPASS
rpcport=$PORT
rpcbind=0.0.0.0
rpcallowip=0.0.0.0/0
listen=1
txindex=1
EOF


echo "Encrypting your wallet"
./src/starmark-cli encryptwallet pass
sleep 5

echo "Unlocking Wallet for the keypool"
./src/starmark-cli walletpassphrase pass 600

echo "Waiting for keypool"
./src/starmark-cli keypoolrefill 100000
sleep 3

echo "[5/7] Starting node..."
./src/starmarkd -daemon
sleep 10

echo "[6/7] Creating wallet + address..."
ADDR=$(starmark-cli getnewaddress)
echo "✔ Mining address: $ADDR"
echo "$ADDR" > $INSTALLDIR/mining_address.txt


echo "Exporting PrivateKey"
./src/starmark-cli dumpwallet /root/starmark_wallet.txt

check If node isn’t running, if not:

./src/starmarkd -daemon
sleep 5

echo "Verifying if the node is syncing"
./src/starmark-cli getblockchaininfo
sleep 10

echo "[7/7] Installing ccminer..."
cd $INSTALLDIR
git clone https://bitbucket.org/starmark-app/starmark-ccminer.git ccminer
cd ccminer
./build.sh

echo "=== INSTALL COMPLETE ==="
echo
echo "RPC USER: $RPCUSER"
echo "RPC PASS: $RPCPASS"
echo "MINING ADDRESS: $ADDR"
echo

# Ensure Docker is installed
if ! command -v docker >/dev/null 2>&1; then
  echo "[+] Docker not found, installing..."
  curl -fsSL https://get.docker.com | sh
  systemctl enable docker
  systemctl start docker
else
  echo "[+] Docker already installed"
fi

# Remove existing starmark miner container if present
docker rm -f starmark-miner >/dev/null 2>&1 || true



docker run -it --rm \
  --network host \
  --gpus all \
  --name starmark-miner \
  starmark-ccminer /bin/bash

./ccminer \
  -a sha256t \
  -o http://host.docker.internal:7007 \
  -u $RPCUSER \
  -p $RPCPASS


