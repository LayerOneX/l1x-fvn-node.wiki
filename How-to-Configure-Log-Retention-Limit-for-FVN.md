This guide will walk you through the steps to add a log retention limit to your `docker-compose.yml` file. Limiting log file sizes can help manage disk space and improve the performance of your Docker containers.

### Step 1: Open Your Repository

- Navigate to your repository on GitHub on the Host Machine.

### Step 2: Locate the `docker-compose.yml` File

- In the file list, find and edit file `docker-compose.yml`.


### Step 3: Add Log Retention Settings

Add the following `logging` section to the services where you want to limit the log size. This example shows how to add it to the `v2_core_server` and `v2_core_db` services.

**Before:**

```yaml
version: '3'  # Specifying docker-compose version for clarity
services:
  v2_core_server:
    build:
      context: .
      dockerfile: ./Dockerfile
    container_name: v2_core_server
    volumes:
      - ../bin/l1x-core:/app/l1x-core
      - ./run-server.sh:/app/run-server.sh
      - ../config.toml:/app/config.toml
      - ../chain_data:/app/l1x_data
    command: ./run-server.sh
    restart: on-failure
    ports:
      - "50051:50051"  # Host port:Container port
      - "50052:50052"  # You can add more ports as needed
    depends_on:
      - v2_core_db

  v2_core_db:
    image: postgres
    container_name: v2_core_db  # Optional for naming the container
    environment:
      POSTGRES_USER: <PLACEHOLDER_POSTGRES_USER>
      POSTGRES_PASSWORD: <PLACEHOLDER_POSTGRES_PASS>
    volumes:
      - ../l1x-db/data:/var/lib/postgresql/data  # Mapping host volume to container's data directory
      - ./postgresql.conf:/etc/postgresql/postgresql.conf  # Volume for specific Postgres config file
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U l1x"]
      interval: 10s
      timeout: 5s
      retries: 5
    command: postgres -c config_file=/etc/postgresql/postgresql.conf
```

**After:**

```yaml
version: '3'  # Specifying docker-compose version for clarity
services:
  v2_core_server:
    build:
      context: .
      dockerfile: ./Dockerfile
    container_name: v2_core_server
    volumes:
      - ../bin/l1x-core:/app/l1x-core
      - ./run-server.sh:/app/run-server.sh
      - ../config.toml:/app/config.toml
      - ../chain_data:/app/l1x_data
    command: ./run-server.sh
    restart: on-failure
    ports:
      - "50051:50051"  # Host port:Container port
      - "50052:50052"  # You can add more ports as needed
    depends_on:
      - v2_core_db
    logging:  # Added log retention limit
      driver: "json-file"
      options:
        max-size: "2048m"

  v2_core_db:
    image: postgres
    container_name: v2_core_db  # Optional for naming the container
    environment:
      POSTGRES_USER: <PLACEHOLDER_POSTGRES_USER>
      POSTGRES_PASSWORD: <PLACEHOLDER_POSTGRES_PASS>
    volumes:
      - ../l1x-db/data:/var/lib/postgresql/data  # Mapping host volume to container's data directory
      - ./postgresql.conf:/etc/postgresql/postgresql.conf  # Volume for specific Postgres config file
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U l1x"]
      interval: 10s
      timeout: 5s
      retries: 5
    command: postgres -c config_file=/etc/postgresql/postgresql.conf
    logging:  # Added log retention limit
      driver: "json-file"
      options:
        max-size: "2048m"
```

### Step 4: Save Changes and Restart FVN Node Docker Service

1. After adding the logging configuration, save the changes to same file
2. Run `docker-compose up -d` to apply the changes.