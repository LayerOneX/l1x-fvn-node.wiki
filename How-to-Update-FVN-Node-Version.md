This guide provides instructions to update the FVN Node version. Follow these steps to ensure your node is up-to-date.

## Step 1: Access Your Host
First, enter your host machine:

```bash
cd ~/l1x-fvn-node-public/
```

## Step 2: Verify Git Remote
Ensure that the Git remote URL is correct by running the following command:

```bash
git remote -v
```

You should see the following output:

```
origin  https://github.com/L1X-Foundation-Public/l1x-fvn-node-public.git (fetch)
origin  https://github.com/L1X-Foundation-Public/l1x-fvn-node-public.git (push)
```

## Step 3: Pull Latest Changes
Pull the latest changes from the remote repository:

```bash
git pull origin master
```

## Step 4: Teardown Local Data

Perform Teardown to remove local chain data and syncs the latest one

```bash
sudo chmod +x tearDownL1X.sh
sudo ./tearDownL1X.sh
```

### Step 5: Generate L1X Artifact (Config and Docker Compose file) :

Give executable permission to 'generateArtifact.sh'

```
sudo chmod +x generateArtifact.sh
./generateArtifact.sh
```

Run 'generateArtifact.sh' to Generate L1X Artifact such as config.toml and docker-compose.yml necessary to start the node


- **Default L1X DB Port : 5432**


## Step 6: Configure L1X-Node Credentials  :

Assign Valid L1X Node Credentials **Private Key (without 0x Prefix), Address (without 0x Prefix) and FVN Identifier** without 0x Prefix in **config.toml** file

While replacing keep with double quotation

```
node_private_key = "<REPLACE_NODE_PRIVATE_KEY>"
node_address = "<REPLACE_NODE_ADDRESS>"
fvn_uuid = "<REPLACE_FVN_UUID>"

```

To find FVN Identifier from Link : https://l1xapp.com/node-operator/node-schedule

## Step 7: Start L1X Core :

```bash
sudo ./startL1X.sh
```

## Step 8: View Logs
To ensure that the node is running correctly and to monitor the logs, execute:

```bash
docker logs -f --tail 10 v2_core_server
```

This command will follow the logs and display the last 10 lines.

## Additional Information
For more detailed information or troubleshooting, refer to the official [L1X Foundation GitHub repository](https://github.com/L1X-Foundation-Public/l1x-fvn-node-public).
