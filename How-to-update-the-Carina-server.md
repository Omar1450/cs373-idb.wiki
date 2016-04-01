# Setup
1. Install [Docker Toolbox](https://www.docker.com/products/docker-toolbox)

2. Open Docker Quickstart Terminal

3. Download swe_cluster.zip from the slack chat or from the carina account (click the 'Get access' button).
   This directory has secret keys to access the actual server, so don't commit it.

4. Unzip swe_cluster.zip and move it to ~/swe_cluster:

   ```
   unzip swe_cluster.zip
   mv swe_cluster ~/swe_cluster
   ```
5. Clone this repo and cd into it

# Running/Developing locally

1. Run the run_local script:

   ```
   ./run_local.sh
   ```
2. Look for the ip address it prints and open that in your browser. (You may have to scroll up to see it)

## Making changes

As long as run_local.sh is running, you can now change anything in the app/ directory with your favorite editor and it should automatically update the website locally.

## Debugging
Python exceptions should be logged in the terminal that you ran run_local.sh

# Deploying to Server

1. Make sure the website runs locally
2. Run the push_to_prod script:

   ```
   ./push_to_prod.sh
   ```
3. Open up dudecarry.me! :-)
