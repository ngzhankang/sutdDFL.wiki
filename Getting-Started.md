Contents
---
1. [Our Specs](#our-specs)
2. [Setting up NVIDIA Jetson Orin Nano Dev Kit with only microSD](#setting-up-nvidia-jetson-orin-nano-dev-kit-with-only-microsd)
3. [Setting up Docker to store experiments](#setting-up-docker-to-store-experiments)
4. [Bringing NVIDIA FLARE for project](#bringing-nvidia-flare-for-project)


Our Specs
---
- NVIDIA Jetson Orin Nano Dev Kit, JetPack 6.2.1
- DP to HDMI Cable
- 128GB A2 microSD (Best for write speed to be > 30MB/s. We chose either a U3/V30 and A1/A2 microSD card).
- External monitor, a mouse, and a keyboard.


Setting up NVIDIA Jetson Orin Nano Dev Kit with only microSD
---
Most of the info to set up can be found from the [NVIDIA Jetson Website](https://www.jetson-ai-lab.com/initial_setup_jon_sdkm.html).


Setting up Docker to store experiments
---
If you haven't install `pip3`, I suggest you to do so now.
```bash
sudo apt install python3-pip
```
Identify the microSD card. It should be something like `/dev/mmcblk1p1`, then mount it onto the microsd. Replace `/dev/mmcblk1p1` with your actual device name.
```bash
lsblk
sudo mkdir -p /mnt/microsd
sudo mount /dev/mmcblk1p1 /mtn/microsd
```
Stop docker service.
```bash
sudo systemctl stop docker
```
Then move all the docker info into the microSD card.
```
sudo rsync -aP /var/lib/docker/ /mnt/microsd/docker
```
Once done, point docker to the new location
```bash
sudo nano /etc/docker/daemon.json
```
Add, then save and exit.:
```json
{
  "data-root": "/mnt/microsd/docker"
}
```
Finally, restart docker. and verify if its working. You should see something like: `Docker Root Dir: /mnt/microsd/docker`.
```bash
sudo systemctl daemon-reexec
sudo systemctl restart docker
docker info | grep "Docker Root Dir"
```
Once all is done, install `nvidia-container` package. Most of the remaining instructions are found in the [NVIDIA documentation](https://www.jetson-ai-lab.com/tips_ssd-docker.html#docker).


Bringing NVIDIA FLARE for project
---
It is highly recommended to install NVIDIA FLARE in a virtual environment if you are not using Containerized Deployment with Docker as recommended [in the docs](https://nvflare.readthedocs.io/en/2.4.0/getting_started.html#install-nvidia-flare-in-a-virtual-environment). But in this case to ensure sustainability and scalability, we are going to use [docker](https://nvflare.readthedocs.io/en/2.4.0/getting_started.html#containerized-deployment-with-docker). If your JetPack is a 6.2.1, the SDK already includes the NVIDIA Container Toolkit. More info on [here](https://docs.nvidia.com/jetson/jetpack/install-setup/index.html)
```bash
sudo apt install nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```
Run a sample CUDA container to verify installation.
```bash
sudo docker run --rm --runtime=nvidia --gpus all ubuntu nvidia-smi
```
Your output should resemble the following output:
```bash
+---------------------------------------------------------------------------------------+
| NVIDIA-SMI 540.4.0                Driver Version: 540.4.0      CUDA Version: 12.6     |
|-----------------------------------------+----------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |         Memory-Usage | GPU-Util  Compute M. |
|                                         |                      |               MIG M. |
|=========================================+======================+======================|
|   0  Orin (nvgpu)                  N/A  | N/A              N/A |                  N/A |
| N/A   N/A  N/A               N/A /  N/A | Not Supported        |     N/A          N/A |
|                                         |                      |                  N/A |
+-----------------------------------------+----------------------+----------------------+
                                                                                         
+---------------------------------------------------------------------------------------+
| Processes:                                                                            |
|  GPU   GI   CI        PID   Type   Process name                            GPU Memory |
|        ID   ID                                                             Usage      |
|=======================================================================================|
|  No running processes found                                                           |
+---------------------------------------------------------------------------------------+
```
For me, I prefer to create a new folder called `SUTD` for file management purpose. Once created, make a new Dockerfile to capture base requirements and dependencies.
```bash
cd ~
mkdir SUTD
touch Dockerfile
```
Using any text editor to edit the Dockerfile and paste the following:
```bash

```