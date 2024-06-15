# Deployment of Application

## Step 1
Install docker run time and run the `DockerCompose.yaml` file by below command.

## Step 2

### To run docker compose file follow below command.

#### Note: run the images in `DockerCompose.yaml` file
```bash
docker-compose -f DockerCompose.yaml up -d
```
#### Note: stop the running container in DockerCompose.yaml file.
```bash
docker-compose -f DockerCompose.yaml down
```