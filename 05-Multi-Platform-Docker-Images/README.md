# 05 - Multi-architecture Docker images on Amazon Linux
We are going to create and push a container image with a single tag that contains AMD64 and ARM64 images for the Retail Store UI microservice, using Docker Buildx + QEMU on an x86_64 (amd64) EC2 with Amazon Linux VM. Then, let's publish it to the Docker Hub.

## Host sanity check
```
cat /etc/os-release | sed -n '1,6p'     # Amazon Linux 
uname -m                                # expect: x86_64
```

## Ensure Buildx/BuildKit is available
```
export DOCKER_BUILDKIT=1
docker buildx version
```

## Install binfmt/QEMU emulators (cross-architecture)
```
# Reinstall QEMU binfmt handlers
docker run --privileged --rm tonistiigi/binfmt --install all

# OR explicitly for arm64 + amd64
docker run --privileged --rm tonistiigi/binfmt --install arm64,amd64
```

If the host reboots and cross-architecture stops working, re-run the `docker run --privileged --rm tonistiigi/binfmt --install all` command.

Ideally you should now see both`linux/amd64` and `linux/arm64` in platforms. On Amazon Linux, linux/arm64 might not appear in the builder list. That’s expected behavior on Amazon Linux. Don’t worry, the multi-arch build still works fine. Always confirm using imagetools inspect after pushing.

## Configure Docker Hub variables
```
# UPDATED FOR YOUR ENVIRONMENT
export DOCKERHUB_USER="dilanperera"       # CHANGE
export DH_REPO="retail-ui-multiarch"      # repo name under your namespace
export TAG="1.0.0"                        # image tag

# DERIVED
export IMAGE="${DOCKERHUB_USER}/${DH_REPO}:${TAG}"
echo $IMAGE

# Login to Docker Hub (will prompt for password or PAT)
docker login -u "${DOCKERHUB_USER}"
```

## Download the application code
```
# Create a Folder
mkdir demo-multiarch
cd demo-multiarch

# Download the Application Source
wget https://github.com/aws-containers/retail-store-sample-app/archive/refs/tags/v1.3.0.zip

# Unzip Application Source
unzip v1.3.0.zip

# Change Directory to UI Source folder
cd retail-store-sample-app-1.3.0/src/ui
cat Dockerfile
```

## Build and push the multi-platform image (AMD64 + ARM64)
- The first build can take a long time (30-45 minutes).
- This is mainly because the ARM64 build on an x86 host uses QEMU or binfmt emulation, which is 5–10× slower than - native amd64.
- Buildx caches layers. Subsequent builds (with no code or minor code changes) will be much faster.
```
DOCKER_BUILDKIT=1 docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t "${IMAGE}" \
  --push .
```

As you can see below, both stages of AMD64 and ARM64 images are being built.

<img src="../images/docker-multi-platform-build.PNG" alt="Docker multi-platform build" style="width:700px;"/></br>

This produces **one tag (1.0.0)** with a manifest list containing both architectures. ARM64 build may take longer (5–10× slower) on x86 hosts because it uses QEMU emulation. Be patient it might take 15 to 20 minutes for these builds to complete

## Verify the pushed manifest
```
docker buildx imagetools inspect "${IMAGE}"
# Look for entries for linux/amd64 and linux/arm64
```

## AMD64: Run and test the containers
```
# List Docker Containers
docker ps

# Run Docker Container using new Docker Image 
docker run --name myapp1-amd64 -p 8888:8080 -d ${IMAGE}

# List Docker Images
docker images

# List Docker Containers
docker ps

# Access in browser
http://<EC2-Public-IP>:8888
```

## ARM64: Run and test the containers
You must first deploy an ARM64 VM on AWS (Graviton silicon) to perform this testing.
Host Sanity check
```
cat /etc/os-release | sed -n '1,6p'     # Amazon Linux 
uname -m                                # expect: aarch64
```

Next, install Docker on that that VM.
```
# Install Docker
sudo dnf update -y
sudo dnf install docker -y
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ec2-user
docker --version

# Exit and Relogin to VM
exit and relogin

# Run a sample Docker Container
docker run hello-world
```

Now, run and test the container. Make sure the port 8889 is opened in the security group of the VM to ensure the app container can be reached from public internet.
```
# List Docker Containers
docker ps

# Run Docker Container using new Docker Image 
docker run --name myapp1-arm64 -p 8889:8080 -d ${IMAGE}

# List Docker Images
docker images

# List Docker Containers
docker ps

# Access in browser
http://<EC2-Public-IP>:8889
```

## Create a multi-platform V2 image (Optional)
We must upgrade the tag to version 2.0.0 first.
```
# UPDATED FOR VERSION 2.0.0
export DOCKERHUB_USER="dilanperera"       # CHANGE
export DH_REPO="retail-ui-multiarch"      # repo name under your namespace
export TAG="2.0.0"                        # image tag

# DERIVED
export IMAGE="${DOCKERHUB_USER}/${DH_REPO}:${TAG}"
echo $IMAGE

# Login to Docker Hub (will prompt for password or PAT)
docker login -u "${DOCKERHUB_USER}"
```

Change the homepage file content for version 2.0.0.
```
# Make change to file
cd /home/ec2-user/demo-multiarch/retail-store-sample-app-1.3.0/src/ui/src/main/resources/templates

# Command to Make That Change via Terminal (No Manual Editing)
sed -i 's/Secret Shop<\/span>/Secret Shop - V2 Version<\/span>/' home.html

# Verify it has Worked:
grep 'Secret Shop' home.html

```

Now, we can build the version 2.0.0 multi-platform image and push it.
```
# Back to the Dockerfile path
cd /home/ec2-user/demo-multiarch/retail-store-sample-app-1.3.0/src/ui

# Build the multi-platform image
DOCKER_BUILDKIT=1 docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t "${IMAGE}" \
  --push .
```

Once the Docker image is pushed to the Docker Hub we can run the version 2 app. Ensure the port 8890 of the VM is opened to public traffic.
```
# List Docker Containers
docker ps

# Run Docker Container using new Docker Image 
docker run --name myapp-v2-amd64 -p 8890:8080 -d ${IMAGE}

# List Docker Images
docker images

# List Docker Containers
docker ps

# Access in browser
http://<EC2-Public-IP>:8890
```

You may now cleanup/prune unused images if you wish to.