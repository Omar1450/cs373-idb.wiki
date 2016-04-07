## Hosting
We used Docker Swarm Cluster on Carina as our production deployment environment to get our web application hosted on a Rackspace Server. We used the example web application provided on the Carina tutorial as a base for our own web application.

### Building and Pushing the Images
In order to pull our images to every segment of our cluster we needed to push them to Docker Hub. In order to push the images we first had to declare them with this command.

````$ declare -a images=(app db lb)````

We then implemented a for loop in order to push all of our images, this one to be exact.

```
$ for image in "${images[@]}" ; do
    IMAGE_NAME=pythonwebapp_${image}
    docker build -t ${DOCKER_HUB_USERNAME}/${IMAGE_NAME} ${image}
    docker push ${DOCKER_HUB_USERNAME}/${IMAGE_NAME}```
done
```

## Running our application
First, in order to run the web app we need to set up the environment variables specifically the MY-SQL username, password, and root password. Using the echo commands to set the MY-SQL variables. Next, we used the docker-compose up command in order to build the necessary components such as the database and then run the application. We then used the docker-compose command to run the create-db command to initialize our database. We will not have the database set up in this phase. We are then given an IP address where our website is hosted.
Flask

In our app.py file we have the route set to return the static html file depending the url extension after the slash. 