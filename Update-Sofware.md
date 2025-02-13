# Update from -> v1.0.0 to v1.1.0

> [!Caution]
> Docker container update required!<br>
> The current docker container must must be removed by the commands below!

```shell
sudo docker compose down --rmi all --volumes --remove-orphans

sudo git pull
sudo git fetch --tags
sudo git checkout v1.1.0

# check that you are on the correct release by using the following command
sudo git branch 

sudo docker compose up -d

```