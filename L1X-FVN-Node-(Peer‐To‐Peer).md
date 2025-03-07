## Step 1: Configure Your Host
 
### Create a Droplet
- Reference: [How to create a droplet on Digital Ocean](https://docs.digitalocean.com/products/droplets/how-to/create/)
 
### Generate SSH Key
- Reference: [Generating an SSH key (YouTube video)](https://youtu.be/XBH4AzFR6yk?t=395)
 
## Step 2: Set Up Instance
 
1. **Select Deploy a virtual machine**
 
![Deploy a virtual machine](https://github.com/L1X-Foundation-Public/l1x-fvn-node-public/assets/129934673/c0d16116-f47c-40c1-960f-e97dc129e484)
 
 
2. **Select Deploy on Ubuntu Server**
 
![Deploy on Ubuntu Server](https://github.com/L1X-Foundation-Public/l1x-fvn-node-public/assets/129934673/683afac7-18ed-4e39-8cce-155faa1672b5)
 
 
3. **Choose a Region for Your Node**
 
![Choose a Region](https://github.com/L1X-Foundation-Public/l1x-fvn-node-public/assets/129934673/d642c48c-6026-40d8-bf72-627d4c072f30)
 
4. **Select OS Type**
![Select OS Type](https://github.com/L1X-Foundation-Public/l1x-fvn-node-public/assets/129934673/1018b553-e3e6-4fc6-9edf-dd7bd7292912)
 
5. **Select the Droplet Plan**
    - RAM: 8GB Minimum
    - Storage: 100GB Minimum
    - CPU: 4 CPU/vCPU min
 
![Select Droplet Plan](https://github.com/L1X-Foundation-Public/l1x-fvn-node-public/assets/129934673/ffd972ad-9e10-4852-b847-5218f97789be)
 
    **Feel free to Select Any Region as long as the configuration is available in the given region**
 
6. **Add a Backup Plan**
 
 
![Add Backup Plan](https://github.com/L1X-Foundation-Public/l1x-fvn-node-public/assets/129934673/95dddcec-ee5f-48c0-9898-fc0c206f6a61)
 
 
7. **Select Password as your Authentication Method**
<img width="1245" alt="Screenshot 2024-09-03 at 6 48 15 PM" src="https://github.com/user-attachments/assets/3ed4f689-926c-4e73-9f4c-734690af71fe">

8. **Complete the Process by Clicking Create Droplet and wait until ready**
 
## Step 3: Login/SSH into Your Host: Access Droplet Console
![Access Droplet Console](https://github.com/user-attachments/assets/889a4e05-2c6b-4ad3-b120-cc98b1148674)

## Step 3.1: Launch Console
![Launch Console](https://github.com/user-attachments/assets/2c32bd3a-2775-4ca6-86b0-a03b9524f00d)

### Output:
```bash
root@ubuntu-s-4vcpu-8gb-sgp1-01:~#
```

## Step 4: Clone the Repository
 
```bash
git clone https://github.com/LayerOneX/l1x-core.git
```
```bash
cd l1x-core
```

Verify the files:
```bash
ls
```
<img width="452" alt="image" src="https://github.com/user-attachments/assets/800e9b98-3026-4dfe-bd0b-93d4aaae5413" />

## Step 5 Install Docker

```bash
apt-get update
```
```bash
apt-get install -y docker.io
```
```bash
service docker start
```
```bash
systemctl enable docker
```
```bash
systemctl start docker
```
## Step 6: Install Docker Compose
```bash
curl -L https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
```
```bash
chmod +x /usr/local/bin/docker-compose
```
## Step 7: Check Docker Status
```bash
docker -v
```
```bash
docker-compose -v
```
 
## Step 8: Set Database Credentials for docker-compose.yml
```bash
nano docker-compose.yml
```
<img width="452" alt="image" src="https://github.com/user-attachments/assets/554575a0-b5d4-40ec-bdab-af890768b82b" />

## Step 9:  Copy config.toml.example to edit
```bash
cp config.toml.example config.toml
```
 
 
## Step 10: Update the config.toml File with the same username and password set in docker-compose.yml
```bash
nano config.toml
```
<img width="421" alt="image" src="https://github.com/user-attachments/assets/859d1f6d-e870-4274-8c0a-f907a5e99098" />

- Replace the placeholders with your credentials:
 
```bash
node_private_key = "<YOUR PRIVATE KEY GOES HERE>" Note: node_private_key will be without 0x prefix
node_address = "<YOUR PUBLIC KEY GOES HERE>"  Note: node_address will be without 0x prefix
node_verifying_key = "" Note: node_verifying_key will be blank with quotes as in the file.
```

## Step 10: Building from Source using and and docker-compose
1.   Set executable permissions:
```bash
chmod +x ./run_l1x_core_node.sh
```
```bash
chmod +x ./docker-compose-entrypoint.sh
```
2. Build the binary:
```bash
rm -rf target/
```
```bash
docker build -f Dockerfile-build -t l1x-v2-compiler .
```
```bash
docker run --rm -v .:/build l1x-v2-compiler
```

The binary will be created in the target/release folder. 
 
## Step 11: Running A Full Node
1.   Start the node using Docker Compose:
```bash         
./docker-compose-entrypoint.sh
```
- After starting, Please wait for at least 2 hours to completely sync to current chain state:

## Step 12: View Logs

```bash
docker logs -f --tail 10 l1x_core_node
```
 
---
 
This guide outlines each step necessary to set up an FVN node for the L1X chain on Digital Ocean, providing clear instructions and relevant resources to ensure a smooth setup process.
