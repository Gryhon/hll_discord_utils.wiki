# General
> [!Note]
> When performing an update, always proceed step by step, upgrading only to the next higher version each time. Skipping multiple versions has not been tested and is therefore not supported!

***

# Update from -> v1.0.0 to v1.1.0

> [!Caution]
> Docker container update required!<br>
> The current docker container must be removed by the commands below!

> [!Note]
> The configuration will be changed. A backup of the original configuration is automatically created.

```shell
sudo docker compose down --rmi all --volumes --remove-orphans

sudo git pull
sudo git fetch --tags
sudo git checkout v1.1.0

# check that you are on the correct release by using the following command
sudo git branch 

sudo docker compose up -d

```
Read the Change History! [v1.1.0](https://github.com/Gryhon/hll_discord_utils/releases)

***

# Update from -> v1.1.0 to v1.1.1

```shell
sudo docker compose down

sudo git pull
sudo git fetch --tags
sudo git checkout v1.1.1

# check that you are on the correct release by using the following command
sudo git branch 

sudo docker compose up -d

```

# Update from -> v1.1.1 to v1.1.2

```shell
sudo docker compose down

sudo git pull
sudo git fetch --tags
sudo git checkout v1.1.2

# check that you are on the correct release by using the following command
sudo git branch

sudo docker compose up -d

```

# Update from -> v1.1.2 to v1.1.3

```shell
sudo docker compose down

sudo git pull
sudo git fetch --tags
sudo git checkout v1.1.3

# check that you are on the correct release by using the following command
sudo git branch

sudo docker compose up -d

```

# Update from -> v1.1.3 to v1.1.4

```shell
sudo docker compose down

sudo git pull
sudo git fetch --tags
sudo git checkout v1.1.4

# check that you are on the correct release by using the following command
sudo git branch

sudo docker compose up -d

```

# Update from -> v1.1.4 to v1.1.5

```shell
sudo docker compose down

sudo git pull
sudo git fetch --tags
sudo git checkout v1.1.5

# check that you are on the correct release by using the following command
sudo git branch

sudo docker compose up -d

```

# Update from -> v1.1.5 to v2.0.0
> [!Caution]
> Be aware, two additional bot permissions need to be granted. Check the wiki!

> [!Note]
> In this update, the configuration will be updated automatically. The program automatically creates a backup. Nevertheless, please verify that all settings have been applied correctly.

```shell
sudo docker compose down

sudo git pull
sudo git fetch --tags
sudo git checkout v2.0.0

# check that you are on the correct release by using the following command
sudo git branch

sudo docker compose up -d

```

Read the Change History! (https://github.com/Gryhon/hll_discord_utils/releases)

***