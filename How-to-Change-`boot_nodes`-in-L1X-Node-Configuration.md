This guide will walk you through the process of updating the `boot_nodes` in both the main `config.toml` and the runtime `config.toml` located in the `chain_data/l1x` directory. Follow these steps to ensure a smooth update.

## Prerequisites

- Access to the L1X node directory.
- Knowledge of where your `config.toml` files are located.
- Basic understanding of the L1X node setup.

## Bootnode Lists

Here are the default and new bootnode addresses to be included:

```
[
    "/ip4/13.233.82.200/tcp/5010/p2p/FVN_BOOTNODE-1",
    "/ip4/13.232.194.242/tcp/5010/p2p/FVN_BOOTNODE-2",
    "/ip4/3.110.183.243/tcp/5010/p2p/FVN_BOOTNODE-3",
    "/ip4/3.108.252.128/tcp/5010/p2p/FVN_BOOTNODE-4",
    "/ip4/65.2.29.20/tcp/5010/p2p/FVN_BOOTNODE-5",
    "/ip4/13.233.148.1/tcp/5010/p2p/FVN_BOOTNODE-6",
    "/ip4/65.0.17.246/tcp/5010/p2p/FVN_BOOTNODE-7",
    "/ip4/13.233.198.52/tcp/5010/p2p/FVN_BOOTNODE-8"
]
```

## Steps to Update `boot_nodes`

### 1. Navigate to the Main Configuration Directory

First, navigate to the root directory where your main `config.toml` file is located.

```bash
cd /path/to/your/l1x/node
```

### 2. Open the Main `config.toml` File

Use a text editor of your choice to open the main `config.toml` file. For example, you can use `nano` or `vim`:

```bash
nano config.toml
```

### 3. Locate the `boot_nodes` Configuration in Main Config

Scroll through the file until you find the `boot_nodes` setting. It should look something like this:

```toml
# Sync Config
sync_node_time_interval = 20  # interval in seconds. Archive node uses this to sync with boot node
boot_nodes = ["/ip4/13.233.82.200/tcp/5010/p2p/FVN_BOOTNODE-1","/ip4/13.232.194.242/tcp/5010/p2p/FVN_BOOTNODE-2","/ip4/3.110.183.243/tcp/5010/p2p/FVN_BOOTNODE-3","/ip4/3.108.252.128/tcp/5010/p2p/FVN_BOOTNODE-4"]  # addresses of the boot node
archive_nodes = ["https://v2-mainnet-archive.l1x.foundation/"]  # base url of s3 bucket
archive_public_key = "03aa7c205ddb5048408f48de46002c171a712613058c8ee12c73aeeed5ae016f2b"  # public key of archive node
snapshot_time_interval = 28800  # interval in seconds. Archive node uses this to create snapshot
disable_snapshot = false
```

### 4. Update the `boot_nodes` Values in Main Config

Replace the existing `boot_nodes` addresses with your new values. Make sure to maintain the correct format. For example:

```
boot_nodes = [
    "/ip4/13.233.82.200/tcp/5010/p2p/FVN_BOOTNODE-1",
    "/ip4/13.232.194.242/tcp/5010/p2p/FVN_BOOTNODE-2",
    "/ip4/3.110.183.243/tcp/5010/p2p/FVN_BOOTNODE-3",
    "/ip4/3.108.252.128/tcp/5010/p2p/FVN_BOOTNODE-4",
    "/ip4/65.2.29.20/tcp/5010/p2p/FVN_BOOTNODE-5",
    "/ip4/13.233.148.1/tcp/5010/p2p/FVN_BOOTNODE-6",
    "/ip4/65.0.17.246/tcp/5010/p2p/FVN_BOOTNODE-7",
    "/ip4/13.233.198.52/tcp/5010/p2p/FVN_BOOTNODE-8"
]
```

### 5. Save and Close the Main Config File

After making your changes, save the file and exit the editor. In `nano`, you can do this by pressing `Ctrl+O` to save and `Ctrl+X` to exit. In `vim`, press `Esc`, type `:wq`, and hit `Enter`.

### 6. Navigate to the Runtime Configuration Directory

Next, navigate to the directory where your runtime `config.toml` file is located. This is typically in the `chain_data/l1x` directory.

```bash
cd /path/to/your/l1x/node/chain_data/l1x
```

### 7. Open the Runtime `config.toml` File

Use a text editor to open the runtime `config.toml` file:

```bash
nano config.toml
```

### 8. Locate the `boot_nodes` Configuration in Runtime Config

Scroll through the file until you find the `boot_nodes` setting, similar to the one in the main config.

### 9. Update the `boot_nodes` Values in Runtime Config

Replace the existing `boot_nodes` addresses with your new values:

```toml
boot_nodes = [
    "/ip4/13.233.82.200/tcp/5010/p2p/FVN_BOOTNODE-1",
    "/ip4/13.232.194.242/tcp/5010/p2p/FVN_BOOTNODE-2",
    "/ip4/3.110.183.243/tcp/5010/p2p/FVN_BOOTNODE-3",
    "/ip4/3.108.252.128/tcp/5010/p2p/FVN_BOOTNODE-4",
    "/ip4/65.2.29.20/tcp/5010/p2p/FVN_BOOTNODE-5",
    "/ip4/13.233.148.1/tcp/5010/p2p/FVN_BOOTNODE-6",
    "/ip4/65.0.17.246/tcp/5010/p2p/FVN_BOOTNODE-7",
    "/ip4/13.233.198.52/tcp/5010/p2p/FVN_BOOTNODE-8"
]
```

### 10. Save and Close the Runtime Config File

After making your changes, save the file and exit the editor.

### 11. Teardown Local Data 

Perform Teardown which basically removes local chain data and syncs the latest one

```bash
sudo chmod +x tearDownL1X.sh
sudo ./tearDownL1X.sh
```

### 12. Restart the L1X Node

To apply the changes, restart your L1X node. Navigate to the root of your node directory and run the restart script:

```bash
cd /path/to/your/l1x/node
./startL1X.sh
```