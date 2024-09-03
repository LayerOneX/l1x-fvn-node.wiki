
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

    **Fee free to Select Any Region as long as the configuration are available in the given region**

6. **Add a Backup Plan**


![Add Backup Plan](https://github.com/L1X-Foundation-Public/l1x-fvn-node-public/assets/129934673/95dddcec-ee5f-48c0-9898-fc0c206f6a61)


7. Select Password as your Authentication Method
<img width="1245" alt="Screenshot 2024-09-03 at 6 48 15 PM" src="https://github.com/user-attachments/assets/3ed4f689-926c-4e73-9f4c-734690af71fe">


8. **Complete the Process by Clicking Create Droplet**

    ![Create Droplet](https://prod-files-secure.s3.us-west-2.amazonaws.com/1e8b5de1-8bec-4389-9e52-0b24de22d233/56443499-797a-44ed-812a-0b557460dfbb/Untitled.png)

9. **Wait Until Ready**

    ![Droplet Ready](https://prod-files-secure.s3.us-west-2.amazonaws.com/1e8b5de1-8bec-4389-9e52-0b24de22d233/58851131-448d-4c6d-8f34-71e98240f286/Untitled.png)

## Step 3: Login/SSH into Your Host: Access Droplet console
<img width="1309" alt="Screenshot 2024-09-03 at 6 50 13 PM" src="https://github.com/user-attachments/assets/889a4e05-2c6b-4ad3-b120-cc98b1148674">

## Step 3.1: Launch Console console
<img width="1372" alt="Screenshot 2024-09-03 at 6 51 09 PM" src="https://github.com/user-attachments/assets/2c32bd3a-2775-4ca6-86b0-a03b9524f00d">

Output:

```bash
root@ubuntu-s-4vcpu-8gb-sgp1-01:~#
```

## Step 4: Clone the Repository

```bash
git clone https://github.com/L1X-Foundation-Public/l1x-fvn-node-public.git
cd l1x-fvn-node-public
```

- Verify the files:

```bash
ls
```

![List Files](https://prod-files-secure.s3.us-west-2.amazonaws.com/1e8b5de1-8bec-4389-9e52-0b24de22d233/15afe19a-a024-4eee-91fd-1df5ad78fff2/Screenshot_2024-06-07_at_1.02.36_pm.png)

## Step 5: Install Docker

- Reference: [Installing Docker](https://www.notion.so/Installing-Docker-a6dc27229e6444e985aee86ccb837b98?pvs=21)

## Step 6: Install Docker Compose

- Reference: [Installing Docker Compose](https://www.notion.so/Installing-Docker-Compose-91b3911dfa27494995f3651cb770ca01?pvs=21)

## Step 7: Check Docker Status

```bash
sudo systemctl status docker
```

## Step 8: Generate L1X Artifact (Config and Docker Compose File)

- Give executable permission to 'generateArtifact.sh'

```bash
sudo chmod +x generateArtifact.sh
./generateArtifact.sh
```

## Step 9: Update the config.toml File

```bash
nano config.toml
```

- Replace the placeholders with your credentials:

```bash
node_private_key = "<REPLACE_NODE_PRIVATE_KEY>"
node_address = "<REPLACE_NODE_ADDRESS>"
fvn_uuid = "<REPLACE_FVN_UUID>"
```

## Step 10: Start L1X Node

```bash
sudo chmod +x startL1X.sh
./startL1X.sh
```

- After starting, Please wait for atleast an hour to completely sync to current chain state:


## Step 11: View Logs

```bash
docker logs -f --tail 10 v2_core_server
```

---

This guide outlines each step necessary to set up an FVN node for the L1X chain on Digital Ocean, providing clear instructions and relevant resources to ensure a smooth setup process.