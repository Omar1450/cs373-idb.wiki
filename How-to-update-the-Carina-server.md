# Setup
1. Install [Docker Toolbox](https://www.docker.com/products/docker-toolbox)

2. Open Docker Quickstart Terminal

3. Download cs373_idb.zip from the slack chat or from the carina account (click the 'Get access' button).
   This directory has secret keys to access the actual server, so don't commit it.

4. Unzip cs373_idb.zip and move it to ~/carina_creds:

   ```
   unzip cs373_idb.zip
   mv cs373_idb ~/carina_creds
   ```
5. Clone this repo and cd into it

# Running/Developing locally

1. Run the run_local script:

   ```
   ./run_local.sh
   ```
2. Use the username and password mentioned in Slack for mysql if prompted.

2. Look for the ip address it prints and open that in your browser. (You may have to scroll up to see it)

## Making changes

As long as run_local.sh is running, you can now change anything in the app/ directory with your favorite editor and it should automatically update the website locally.

# Deploying to Server

1. Make sure the website runs locally
2. Run the push_to_prod script:

   ```
   ./push_to_prod.sh
   ```
3. Open up dudecarry.me! :-)

### Skipping push to docker-hub

If you haven't changed the code at all and want to skip the step of pushing to docker-hub, run the script with a -s flag to speed it up.

```
./push_to_prod.sh -s
```

#Debugging

If connecting to the actual server first run `source ~/carina_creds/docker.env`.

* Python exceptions should be logged in the terminal if you ran locally with `run_local.sh`
* Run `docker ps -a` to list containers.
* View logs with `logs <container name or id>`
* ssh into containers with `docker exec -it <container name or id> bash`