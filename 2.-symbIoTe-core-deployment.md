•	Run: `docker swarm init `if the node is not a swarm manager. Note this command is only done in the first deployment when setting the docker swarm and not when redeploying the stack. We use the swarm mode so that secrets are encrypted during transit and at rest. Docker secrets are only available to swarm services and not to standalone containers. 

•	Run `docker stack deploy -c docker-compose-swarm-core.yml -c docker-compose-prod-swarm-core.yml {docker stack name}` to deploy the service stack. The {docker stack name} is the name of the service stack. It is the same defined in $1.5 and in our case we use “symbiote-core”.
### 2. symbIoTe core deployment

•	Run `docker stack ls` to list the stack and check the number of services used.

•	Run `docker image ls` to check that all images have been created. It may take a while to pull all the images from DockerHub for the first time.

•	Run `docker service ls` to list the services and check their status. Wait until the actual number of tasks (replicas) for each service is not 0.

•	Run` docker logs <service_name> -f` to get access to and follow the logs of a service. A service is ready when a message similar to 'Started <ser-vice_name> in 105.045 seconds (JVM running for 112.933)' appears in the logs of the service.

•	Run `sudo service docker restart` to restart the docker service stack if needed and repeat the steps.

•	Run `docker stack rm {docker stack name}` to stop the application and remove the service stack. Services, networks, and secrets associated with the stack will be removed. Note that {docker stack name} is equal to “symbiote-core” string in SHAPES project.

•	You can run `docker swarm leave --force` to leave the swarm (note that this is not required for redeploying the stack but only if you stop using the node for docker swarm).
