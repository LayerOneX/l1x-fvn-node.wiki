# L1X FVN Node Setup Guide

## System Requirements:
- Operating System: Linux (recommended), MacOS
- RAM: 4 GB Minimum
- Storage: 10 GB Minimum
- CPU: 2 CPU/vCPU min
- Docker: Version 24.0.7 or higher, build afdd53b
- Docker Compose: Version 1.29 or higher

This node stores block headers only. It does not execute transactions, holds no account
or contract state, and downloads no snapshot, so it needs a fraction of what a validator
or archive node needs. Measured on a node that had been running and contributing for
several hours: 13 MB of memory for the node, 85 MB for its database, and a 9 MB database
on disk that stays that size because older headers are pruned. The figures above leave
room for the Docker images, which are about 1.8 GB, and for logs.

## Already Running a Node? Read This Before Upgrading

> **New users:** this section is not for you. Skip it and go straight to [Step 0: Git Clone the repository](#step-0-git-clone-the-repository).
>
> **Existing node operators:** if you already have an L1X FVN node running, complete the steps below first, then continue from **Step 0**.

### Important Instructions Before Upgrading Your Node

Please read and follow these instructions carefully before upgrading your node.

> ⚠️ **Important:** Before starting the upgrade, securely save all your existing node details from your current `config.toml` file, including:
> - **Node Address** (`node_address`)
> - **Node UUID** (`fvn_uuid`)
> - **Private Key** (`node_private_key`)
>
> Keep these details safe and **do not share them with anyone**. They are essential for your node, and you will need to enter them again in **Step 3** of the setup below.

You can display them from inside your current node folder with:

```
grep -E "node_private_key|node_address|fvn_uuid" config.toml
```

Copy the values somewhere safe before continuing. The teardown in Upgrade Step 1 removes the existing node setup, including `chain_data`.

Follow these steps to upgrade your node:

#### Upgrade Step 1: Stop and remove the existing node setup

Run this from inside your current node folder:

```
sudo chmod +x tearDownL1X.sh
sudo ./tearDownL1X.sh
```

#### Upgrade Step 2: Navigate to the parent directory

```
cd ..
```

#### Upgrade Step 3: Create a new folder

Create a new folder for the upgraded node setup. For example:

```
mkdir Folder_name
cd Folder_name
```

Replace `Folder_name` with any name you like.

#### Next: Continue with the setup

From inside the new folder, continue with **Step 0: Git Clone the repository** below and follow every step. In **Step 3: Configure L1X-Node Credentials**, enter the Node Address, Node UUID and Private Key you saved above.

## Useful Links:
- YouTube Tutorial: [Watch the Setup Guide on YouTube](https://www.youtube.com/watch?v=rVmyP-yaMTA)
- GitHub Wiki: [Visit the GitHub Wiki for Detailed Documentation](https://github.com/L1X-Foundation-Public/l1x-fvn-node-public/wiki)

## Prerequisites:
Ensure that you have Git, Docker and Docker Compose installed on your system:

### Step 0: Git Clone the repository

```
git clone https://github.com/LayerOneX/l1x-fvn-node.git
cd l1x-fvn-node
```


### Step 1: Docker and Docker Compose Installation
  
#### Docker Installation:
- Visit the Docker documentation for installation instructions: [https://docs.docker.com/get-docker/](https://docs.docker.com/get-docker/)

#### Docker Compose Installation:
- Visit the Docker Compose documentation for installation instructions: [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/)

#### Post Installation:
- To run Docker without root privileges: [https://docs.docker.com/engine/install/linux-postinstall/](https://docs.docker.com/engine/install/linux-postinstall/)

### Step 2: Generate L1X Artifact (Config and Docker Compose file) :

Give executable permission to 'generateArtifact.sh'

```
sudo chmod +x generateArtifact.sh
./generateArtifact.sh
```

Run 'generateArtifact.sh' to Generate L1X Artifact such as config.toml and docker-compose.yml necessary to start the node


- **Default L1X DB Port : 5432**

### Step 3: Configure L1X-Node Credentials  :

Assign Valid L1X Node Credentials **Private Key (without 0x Prefix), Address (without 0x Prefix) and FVN Identifier** without 0x Prefix in **config.toml** file

While replacing keep with double quotation

```
node_private_key = "<REPLACE_NODE_PRIVATE_KEY>"
node_address = "<REPLACE_NODE_ADDRESS>"
fvn_uuid = "<REPLACE_FVN_UUID>"

```

To find FVN Identifier from Link : https://l1xapp.com/node-operator/node-schedule


### Step 4: Kickstart L1X-Node :

Provide Executable Permission and Run Executable as follows

```
sudo chmod +x startL1X.sh
./startL1X.sh
```

After Starting , Please wait for at least for 1 hour to Complete 

### Step 5: Keep The Node Running Unattended

Run once, as root:

```
sudo ./configureAutoMaintain.sh
```

This adds a cron entry that runs `autoMaintain.sh` every thirty minutes. That script starts the
node if it has stopped, and carries out a build change that the dashboard has approved. Without
it, a node that stops stays stopped until somebody notices, and an approved build is never
fetched.

It does not pull on a schedule, deliberately: a fleet that pulled every half hour would take up
whatever happened to be in this repository at the time. A pull happens only after a signed
instruction has named a specific build, and only if the fetched build matches it.

> ✅ **Note:** After your node starts, it will begin contributing within 10–15 minutes.


## Directory Structure:
```
.
├── README.md
├── bin
│   ├── commit.log
│   └── l1x-core
├── chain_data
│   └── l1x
│       ├── config.toml
│       └── genesis.json
├── config.toml
├── config.toml.template
├── docker
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── docker-compose.yml.template
│   ├── postgresql.conf
│   └── run-server.sh
├── generateArtifact.sh
└── startL1X.sh
```


- **bin**: 
    - **commit.log**: Commit Log file denoting commit-id for binary file release referenced to L1X code base
    - **l1x-core**: Executable file for running the L1X Core.

- **docker**: 
    - **docker-compose.yml**: Docker compose file for L1X Core and L1X Core DB
    - **Dockerfile**: Docker image for running L1X Core .
    - **v2_core_db.conf**: Configuration file for L1X Core DB (Postgres).
    - **run-server.sh**: A shell script that runs the L1X server (Referenced by Docker Container).

- **config.toml**: A configuration file in TOML format for the L1X Core
- **config.toml.template**: A configuration file template in TOML format for the L1X Core (For Reference Only)


- **startL1X.sh**: A shell script that likely starts the L1X application or L1X Core.

## To Tear Down v2_core_server and v2_core_db including chain_data 

Run

```
sudo chmod +x tearDownL1X.sh
sudo ./tearDownL1X.sh

```


## To View Logs 

Run:

```
docker logs -f --tail 10 v2_core_server
```

The same output is written to `chain_data/l1x/node.log`, which survives a container restart and is
rotated once it passes 50 MB.

### What the node sends back

So that a node can be helped without its owner having to read a terminal, the node reports to L1X
on its own:

- **Every five minutes**: which build it is running, the host kernel, its sync mode, its head
  block, how much disk its database uses, how many headers it holds, and how long it has been up.
- **After a round in which it earned no contribution**: the last 32 KB of the log above, with a
  short reason such as `not_eligible` or `too_far_behind`. Sent when a problem starts and then at
  most once every six hours while it lasts, so a node that stays broken does not keep uploading.
- **When asked from the L1X dashboard**: the last 64 KB of the log.

The dashboard can also ask a node to restart itself, or to move to a named new build. Both arrive
on the reply to one of the reports above — nothing listens on your machine and nothing connects
in. A restart is the node exiting, which Docker then brings back. A build change is the node
writing down which build was approved; the maintenance script above fetches that build, checks it
against the approved fingerprint and refuses anything else. You do not have to pull or restart
anything yourself for either.

Every one of these is signed with the node key already in `config.toml`, so a node can only report
as itself. The log is the node's own output, which includes your node address, your node UUID and
the endpoints it talks to; it does not contain your private key. If you would rather this did not
leave your machine, say so before running the node — it cannot be turned off in the configuration,
because a node that reports nothing cannot be diagnosed and this is how the fleet is supported.

## To Restart L1X Node 

Run:

```
docker restart v2_core_server
```

