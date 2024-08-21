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

## Step 4: If version = 2.3.0 (Optional)
Make changes to the config.toml file:
```bash
echo -e '\nrpc_disable_estimate_fee = false' >> config.toml
echo -e '\nrpc_disable_estimate_fee = false' >> l1x_data/l1x/config.toml
```

## Step 5: Teardown Local Data 

Perform Teardown which basically removes local chain data and syncs the latest one

```bash
sudo chmod +x tearDownL1X.sh
sudo ./tearDownL1X.sh
```

## Step 6: Start L1X Core :

```bash
./startL1X.sh
```

## Step 7: View Logs
To ensure that the node is running correctly and to monitor the logs, execute:

```bash
docker logs -f --tail 10 v2_core_server
```

This command will follow the logs and display the last 10 lines.

## Additional Information
For more detailed information or troubleshooting, refer to the official [L1X Foundation GitHub repository](https://github.com/L1X-Foundation-Public/l1x-fvn-node-public).
