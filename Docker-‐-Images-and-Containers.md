### What is Docker? What are Images and Containers?
- **Docker** is a very popular framework for images and containers and such (and also a privately-held company)
- An **image** is like a blueprint for a container. An image:
  - contains all the code, libraries, environment variables, etc. that will run in the server
  - is immutable
  - doesn't run - it's just a file. It's static
  - is built during CI/CD build time and stored in a registry like DockerHub or AWS ECR (Elastic Container Registry)
- A **container** is a runtime instance of an image
  - 
  - interacts with the virutal machine and 
  - is useful because it knows how to run on pretty much any virtual machine. So when deploying a "server" to the cloud (e.g. AWS ECS), it's typical to deploy a Docker container to EC2 or ECS or Kubernetes. 

### Example stack
- Node.js or Python server code
- Container based on a Docker image
- containerd runtime
- virtual machine running an OS
  - OS e.g. [Amazon Linux 2023](https://aws.amazon.com/linux/amazon-linux-2023/)
  - Often packaged as "AMIs" (Amazon Machine Image), e.g. [Amazon EKS optimized AMazon Linux
- [Hypervisor](https://aws.amazon.com/what-is/hypervisor) - decouples hardware from software. It's like setting up an API whereby a single physical server can support multiple virtual machines. AWS has used [xen](https://xenproject.org/) and their own [Nitro](https://aws.amazon.com/ec2/nitro/) hypervisor (I don't know much about these, just mentioning the names here)
- Firmware
- Hardware in AWS Data Centers, e.g. processors from [Intel](https://aws.amazon.com/intel)

- Once the container is built, the server code is started and runs inside the container for the lifetime of the server.

- A common 

### Learning Docker 
- Short Courses Recommendations
  - [Docker Crash Course](https://www.youtube.com/playlist?list=PL4cUxeGkcC9hxjeEtdHFNYMtCpjNBm3h7), ~2 hrs, YouTube - Net Ninja
  - [Docker Crash Course](https://www.youtube.com/watch?v=pg19Z8LL06w), ~1 hr, YouTube - TechWorld with Nana
  - [Docker Tutorial](https://www.youtube.com/watch?v=pTFZFxd4hOI&ab_channel=ProgrammingwithMosh), ~1 hr, YouTube - Mosh
- Long Courses Recommendations
  - [Docker & Kubernetes](https://www.udemy.com/course/docker-kubernetes-the-practical-guide/), Udemy - Academind
  - [Docker Mastery](https://www.udemy.com/course/docker-mastery/), Udemy - Bret Fisher

### Installing Docker Desktop
- If you are installing Docker Desktop for the first time, good luck! Do some Googling, praying, deep breathing...
  - [Docker](https://www.docker.com/)
  - [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- For several years, the Docker agent has had failures to startup across several different operating systems, so upgrading to the latest version is not recommended. If you have a version that works, stick with it for a while.
- 2023-09-12, Aaron Carver - I'm running MacOS Ventura 13.5.2, Docker Desktop 4.23.0 failed, 4.22.1 failed, 4.18.0 succeeded
  - [Uninstall Docker Desktop](https://docs.docker.com/desktop/uninstall/)
  - For removing files after uninstall Docker on MacOS, this script might help:
  ```sh
  rm -rf ~/Library/Caches/com.docker.docker ~/Library/Cookies/com.docker.docker.binarycookies ~/Library/Group\ Containers/group.com.docker ~/Library/Logs/Docker\ Desktop ~/Library/Preferences/com.docker.docker.plist ~/Library/Preferences/com.electron.docker-frontend.plist ~/Library/Saved\ Application\ State/com.electron.docker-frontend.savedState ~/.docker
  ```
- Check if Docker is installed:
```sh
docker --version
```
- Recommended memory allocation and other settings:
```txt
TODO
```
- Check that the Docker daemon is running
```sh
docker ps
```
- If the daemon is not running, `docker ps` will result in a message like:
```sh
Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
```
- If the daemon is running, `docker ps` will result in a message like:
```
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

### Other
- Note that in practice, most container orchestration services ([AWS ECS](https://aws.amazon.com/ecs/), [Kubernetes](https://kubernetes.io/)) use the [containerd](https://containerd.io/) (pronounced "container d") runtime which 
  - supports the OCI Image Spec ([Open Container Initiative](https://opencontainers.org/), part of the the [Linux Foundation](https://www.linuxfoundation.org/))
  - is now a part of the [Cloud Native Computing Foundation (CNCF)](https://www.cncf.io/)
- In the past, it was more common to use Docker Engine as a container runtime, which is perhaps now just common for local development