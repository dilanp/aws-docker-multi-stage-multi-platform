# 01 - Docker Basics.

## Pull a Docker image from a container registry
```
# List Docker images (should be empty if none are pulled yet)
docker images

# Pull Docker image from Docker Hub
docker pull stacksimplify/retail-store-sample-ui:1.0.0

# Alternatively, pull from GitHub Packages (no download limits)
docker pull ghcr.io/stacksimplify/retail-store-sample-ui:1.0.0

# List Docker images to confirm the image is pulled
docker images
```

## Run the downloaded Docker image
The application in the container image is configured to expose a certain port. So, we map map that port to the port 8888 on the host computer.
```
# Run Docker Container
docker run --name myapp1 -p 8888:8080 -d stacksimplify/retail-store-sample-ui:1.0.0

# Or using GitHub Packages image:
docker run --name myapp1 -p 8888:80 -d ghcr.io/stacksimplify/retail-store-sample-ui:1.0.0
```

## List running Docker containers
```
# List only running containers
docker ps

# List all containers (including stopped ones)
docker ps -a

# List only container IDs
docker ps -q
```

## Connect to a Docker container terminal
### By getting inside the container interactively
```
# Connect to the container's terminal
docker exec -it myapp1 /bin/sh

# Inside the container, you can run the following commands:
## Basic OS Info
uname -a                    # Kernel version and system details
cat /etc/os-release         # Check base OS details
whoami                      # See current user (usually 'root')

## File System + App Structure
pwd                         # Current directory (usually /)
ls                          # List files
ls -l /app                  # Check where app.jar is located (if /app is used)

## Java Runtime
java -version               # Verify Java is installed and check version

## Test Application (from inside container - Container port 8080)
curl http://localhost:8080  # Send a request to the app running inside

## Exit container shell
exit                        # Exit from /bin/sh back to host shell
```

### By executing commands from outside the container
```
# List files/folders in the container's root directory
docker exec -it myapp1 ls

# Test if the application is running inside the container
# Sends a request to the app on port 8080 (internal container port)
docker exec -it myapp1 curl http://localhost:8080
```

## Stop and start Docker containers
You might have to add an inbound security group rule for your EC2 instance to access the running container app from the public internet.
</br><img src="../images/add-security-group-rule.PNG" alt="Add security group rule" style="width:700px;"/></br>

```
# Stop a running container
docker stop myapp1

# Verify the container has stopped
docker ps

# Test if the application is down
curl http://<EC2-Instance-Public-IP>:8888

# Start the stopped container
docker start myapp1

# Verify the container is running
docker ps

# Test if the application is running again
curl http://<EC2-Instance-Public-IP>:8888
```

## Remove Docker containers
```
# Stop the container if it's still running
docker stop myapp1

# Remove the container
docker rm myapp1

# Or force stop and remove the container in one command
docker rm -f myapp1
```

## Remove Docker images
```
# List Docker images
docker images

# Remove Docker image using Image ID
docker rmi xxxxxxxxxx

# Remove Docker image using Image Name and Tag
docker rmi stacksimplify/retail-store-sample-ui:1.0.0
```