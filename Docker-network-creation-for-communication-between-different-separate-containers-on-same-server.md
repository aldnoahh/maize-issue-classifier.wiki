Steps to create user defined network for two docker communication:

1. First, define your user-defined bridge network:

```
sudo docker network create your-network-name
```
2. Then, connect your containers to the network that you just created:

```
sudo docker network connect your-network-name container-1
sudo docker network connect your-network-name container-2
```

OR 
connect with the run command:

```shell
sudo docker run --network=your-network-name your-image
```

Now, containers in the same network your-network-name can talk to each others via container name.



Referrence: 

https://stackoverflow.com/questions/50721424/how-to-add-containers-to-same-network-in-docker

https://www.tutorialworks.com/container-networking/
