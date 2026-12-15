# 02 - Create and push Docker images to the Docker Hub
You must have a Docker Hub account to perform these exercises.

## Login to your Docker account via the command line
```
# Check Docker version
docker version

# Log in to Docker Hub
docker login

# To Logout from Docker Hub (Optional)
docker logout
```

## Download the code to build the Docker image
```
# Create a Folder
mkdir demo-docker-build
cd demo-docker-build

# Download the Application Source
wget https://github.com/aws-containers/retail-store-sample-app/archive/refs/tags/v1.2.4.zip

# Unzip Application Source
unzip v1.2.4.zip

# Make change to file
cd /home/ec2-user/demo-docker-build/retail-store-sample-app-1.2.4/src/ui/src/main/resources/templates
File name: home.html
We are making a change for UI stating V2 at line 

# List to Verify if we are at that file
ls home.html
ls -lrt

# Changes we are doing 
## Before
          The most public <span class="text-primary-400">Secret Shop</span>

## After
          The most public <span class="text-primary-400">Secret Shop - V2 Version</span>          


# Command to Make That Change via Terminal (No Manual Editing)
sed -i 's/Secret Shop<\/span>/Secret Shop - V2 Version<\/span>/' home.html

# Verify It Worked:
grep 'Secret Shop' home.html
```

## Review the Dockerfile
```
# Change Directory to UI Source folder
cd /home/ec2-user/demo-docker-build/retail-store-sample-app-1.2.4/src/ui
cat Dockerfile
```

## Build the Docker image and run it
You might have to add an inbound security group rules for your EC2 instance to access the running container app from the public internet. The ports you must open are 8888 and 8889.
</br><img src="../images/add-security-group-rule-2.PNG" alt="Add security group rule" style="width:700px;"/></br>
```
# Change to the directory containing your Dockerfile
cd /home/ec2-user/demo-docker-build/retail-store-sample-app-1.2.4/src/ui

# Verify Dockerfile before starting the build
ls -lrt Dockerfile
cat Dockerfile

# Build the Docker image
docker build -t retail-store-sample-ui:2.0.0 .

# List Docker images
docker images

# Run the Docker container and verify
docker run --name myapp1-v2 -p 8889:8080 -d retail-store-sample-ui:2.0.0

# Access the V2 application in your browser
http://<EC2-Instance-Public-IP>:8889

## RUN Container V1 on Host port 8888 (TO COMPARE WITH V2)
docker run --name myapp1 -p 8888:8080 -d dilanperera/retail-store-sample-ui:1.0.0

# Access the V1 application in your browser
http://<EC2-Instance-Public-IP>:8888
```

## Tag and push the Docker image to the Docker Hub
```
# List Docker images
docker images

# Tag the Docker image with your Docker username and repository and tag (version)
docker tag retail-store-sample-ui:2.0.0 dilanperera/retail-store-sample-ui:2.0.0

# Push the Docker image to Docker Hub
docker push dilanperera/retail-store-sample-ui:2.0.0

# IMPORTANT NOTE:
# Replace YOUR_DOCKER_USERNAME with your actual Docker Hub username.
```