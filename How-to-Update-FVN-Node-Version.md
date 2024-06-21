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

## Step 4: Restart the L1X-Core Container
Restart the L1X-Core container to apply the updates:

```bash
docker restart v2_core_server
```

## Step 5: View Logs
To ensure that the node is running correctly and to monitor the logs, execute:

```bash
docker logs -f --tail 10 v2_core_server
```

This command will follow the logs and display the last 10 lines.

## Additional Information
For more detailed information or troubleshooting, refer to the official [L1X Foundation GitHub repository](https://github.com/L1X-Foundation-Public/l1x-fvn-node-public).
