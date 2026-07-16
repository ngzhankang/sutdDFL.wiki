Contents
---
1. [Our Specs](#our-specs)
2. [Setting up NVIDIA Jetson Orin Nano Dev Kit with only microSD](#setting-up-nvidia-jetson-orin-nano-dev-kit-with-only-microsd)
3. [Setting up Wifi Connection (How would you even `sudo update` if you don't?)](#setting-up-wifi-connection-how-would-you-even-sudo-update-if-you-dont)
3. [Setting up Docker to store experiments](#setting-up-docker-to-store-experiments)
4. [Creating a Docker Container](#creating-a-docker-container)
5. [Building And Running The Container](#building-and-running-the-container)
6. [Creating a Docker Container, build, run, and distribute to other Jetson devices](#creating-a-docker-container-build-run-and-distribute-to-other-jetson-devices)
7. [Configuring Project in VS Code](#configuring-project-in-vs-code)
 
 
Our Specs
---
- NVIDIA Jetson Orin Nano Dev Kit, JetPack 6.2.1
- CUDA 12.6
- CUDA Driver 540.4.0
- Ubuntu: 22.04.5 LTS
- DP to HDMI Cable
- 128GB A2 microSD (Best for write speed to be > 30MB/s. We chose either a U3/V30 and A1/A2 microSD card).
- External monitor (recommended unless you know what you are doing), a mouse, and a keyboard.
 
 
Setting up NVIDIA Jetson Orin Nano Dev Kit with only microSD
---
Most of the info to set up can be found from the [NVIDIA Jetson Website](https://www.jetson-ai-lab.com/initial_setup_jon_sdkm.html).
For those who set it up with a headless setup, connection of the GPIO pins and reading from terminal and related information can be referenced from [this website](https://developerwiki.proventusnova.com/How_to_NVIDIA_Jetson_Orin_Nano_UART_Console). You can also refer to [right here from the OG NVIDIA documentation.](https://docs.nvidia.com/jetson/archives/r35.4.1/DeveloperGuide/text/AT/BoardAutomation.html#uart-access)

For setting up in headless mode, NVIDIA highly recommends to setup via *Linux OS*, but its totally fine if you don't have one. First flash the microSD card from the [NVIDIA Jetson Website](https://www.jetson-ai-lab.com/initial_setup_jon_sdkm.html). Once that is done, refer to the below steps for the OS that you're using:

<details>
<summary>Setup for macOS:</summary>

### Setup for macOS
> [!NOTE]
> For this setup, you don't have to put the Jetson Orin Nano device in force recovery mode.
1. Before powering on the device, connect the device to your host computer via a Type-C to C cable. Once done, power on the Jetson. For macOS, most of the time the device will be shown as `/dev/cu.usbmodem*`.
2. Run this command in your host terminal to see which one is active. It usually takes a while for it to be rendered out.
```bash
ls /dev/cu.usb* /dev/cu.usbmodem*
```
- If you see `/dev/cu.usbmodem14101...`, use that.
- If you see `/dev/cu.usbserial-FT0RVWSW`, or something like that, use that.
3. This is assuming you have `screen` already installed. Run the screen command.
```bash
# Replace <port_name> with your actual device name from step 2
screen /dev/cu.<port_name> 115200
```
4. Follow the system configuration wizard. In any case if you wish to exit the wizard, press `Control + A`, followed by `K` then `Y`. If the screen is still black, press `Enter` a few times on your keyboard to sort of wake it up.
5. Once setup is done, reboot the entire device once again to trigger final firmware update (if any).
6. Before shutting down the system (or if you wanna switch over to setup wifi connection for SSH, activate MAXN SUPER mode using this command:
```bash
sudo nvpmodel -m 2
```
7. Once all is done, you may proceed with the uncollapsed section.
</details>

<details>
<summary>Setup for WindowsOS:</summary>

### Setup for WindowsOS
stilll a WIP
</details>

 

Setting up Wifi Connection (How would you even `sudo update` if you don't?)
---
[Reference](https://www.jetson-ai-lab.com/archive/hackathon.html#wi-fi-connection)
This part comes handy if you are operating the Jetson in headless mode.
```bash
sudo nmcli device wifi connect ${WIFI_SSID} password ${WIFI_PASSWORD}
```
> [!NOTE]
> Replace `${WIFI_SSID}` and `${WIFI_PASSWORD}` with the actual Wi-Fi facility information.
Once you have your Jetson on the Wi-Fi network, you can try connect to the Jetson via Wi-Fi from your PC also connected to the same Wi-Fi network.<br>
First check what IP address your Jetson got assigned on the wireless network interface.
```bash
ip addr
```
This will show something like `192.168.1.xxx`. Note that down. 
Ensure that SSH is running on the Jetson Device.
```bash
sudo systemctl status ssh
```
If it's not running:
```bash
sudo systemctl enable ssh
sudo systemctl start ssh
```
Then try to SSH in using the IP address. If you connect to another brand new wifi, unfortunately you got to redo the entire step from checking the IP address of your Jetson. The best way to control multiple devices is to connect to a common WIFI router each time you experiment.
```bash
ssh {JETSON_USERNAME}@${JETSON_WIFI_IP}
```
> [!NOTE]
> Replace `{JETSON_USERNAME}` and `${JETSON_WIFI_IP}` with the Jetson username and actual IP address respectively, that you found in above step.

> [!NOTE]
> Sometimes, the Wi-Fi network policy is set up in such way that it does not allow device-to-device connection (like blocking SSH port).
> USB Device Mode still allows you to communicate to Jetson via the USB cable from your PC locally, but that would limit only one PC to access Jetson.
> If you want to have multiple PCs (like of your team members) access Jetson as a server at the same time, but the Wi-Fi network does not allow device-to-device connection, one alternative solution is to bring a Wi-Fi router and form a local network.
 
In the event you find it too annoying to find the IP address of the Jetson Devices (maybe because you have to keep shifting locations/connected to different WIFI/etc.), you can set give each Jetson a *fixed hostname* and use mDNS (avahi) so they resolve as `<JETSON_USERNAME>.local` regardless of network.

On each Jetson device,
```bash
sudo hostnamectl set-hostname <JETSON_USERNAME>
sudo apt install -y avahi-daemon
sudo systemctl enable avahi-daemon
```

Now from any device on the same network:
```bash
ping <JETSON_USERNAME>.local
```

This works on hotspot, WiFi router, anywhere — the IP changes but the `.local` hostname always resolves. So next time when you want to ssh to your Jetson devices from your laptop, simply do this:
```bash
ssh <JETSON_USERNAME>@<JETSON_USERNAME>.local
```

Connecting to SUTD Wifi via VS Code
---
> [!IMPORTANT]  
> YOU MUST connect to your jetson using a USB-to-TTL cable or a Type C-to-C cable before proceeding this part. Failure to do so will result in connection lost when your jetson connects to the new wifi. This also implies that your jetson IP address will also change.

To set up and toy around with the jetson via VS Code, refer to [here](https://www.jetson-ai-lab.com/tutorials/getting-started-with-jetson/#use-vs-code-or-cursor-for-remote-development).

Here, we will introduce how to connect to the school wifi from your terminal. This is assuming that you have established a ssh connection to your jetson via VS Code for easy development.

First, in your terminal, refresh the list of wifi available:
```bash
sudo nmcli device wifi rescan
nmcli device wifi list
```

Once done, ensure that `SUTD_Wifi` is present in the list. We will then connect to the SUTD Wifi. Configs I took reference from [here.](https://gist.github.com/flamanta/dbf769c50e597205f386fd56daa24c4c)
```bash
sudo nmcli connection add type wifi con-name "SUTD_Wifi" ifname wlP1p1s0 ssid "SUTD_Wifi" -- wifi-sec.key-mgmt wpa-eap 802-1x.eap peap 802-1x.phase2-auth mschapv2 802-1x.identity "SUTDSTU\<STUDENT_ID>"
```

Once that is done, you should see `Connection 'SUTD_Wifi' (cbfc5c93-5b95-4ca4-8120-5c48f15beb2a) successfully added.`. Now, we need to add password and disable CA checks.
```bash
sudo nmcli connection modify "SUTD_Wifi" \
  802-1x.password "<YOUR_PASSWORD_HERE>" \
  802-1x.ca-cert ""
```

Once done, we will finally connect to the SUTD Wifi. You should be successfully connected by now.
```bash
sudo nmcli connection up "SUTD_Wifi"
```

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
sudo mount /dev/mmcblk0p1 /mnt/microsd
```
 
> [!IMPORTANT]
> The mount above will not persist after a reboot. To make it permanent, add an entry to `/etc/fstab`:
> ```bash
> echo "/dev/mmcblk0p1 /mnt/microsd ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab
> ```
> This ensures Docker can find its data-root directory after the Jetson restarts.
 
Stop docker service.
```bash
sudo systemctl stop docker
```
Then move all the docker info into the microSD card.
```bash
sudo rsync -aP /var/lib/docker/ /mnt/microsd/docker
```
Once done, point docker to the new location
```bash
sudo nano /etc/docker/daemon.json
```
Add, then save and exit.:
```json
{
  "data-root": "/mnt/microsd/docker",
  "dns": ["8.8.8.8", "8.8.4.4"],
  "default-runtime": "nvidia"
}
```
So once done, it should look like this:
```json
{
    "runtimes": {
        "nvidia": {
            "args": [],
            "path": "nvidia-container-runtime"
        }
    },
    "data-root": "/mnt/microsd/docker",
    "dns": ["8.8.8.8", "8.8.4.4"],
    "default-runtime": "nvidia"
}
```
Finally, restart docker. and verify if its working. You should see something like: `Docker Root Dir: /mnt/microsd/docker`.
```bash
sudo systemctl daemon-reexec
sudo systemctl restart docker
docker info | grep "Docker Root Dir"
```
Once all is done, install `nvidia-container` package. Most of the remaining instructions are found in the [NVIDIA documentation](https://www.jetson-ai-lab.com/tips_ssd-docker.html#docker).
 
 
Creating a Docker Container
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
For file management purposes, create a new folder called `SUTD` and a Dockerfile there.
```bash
cd ~
mkdir SUTD
cd SUTD
touch Dockerfile
```
Open the Dockerfile with any text editor and paste the following:
> [!NOTE]
> [The pytorch image](https://catalog.ngc.nvidia.com/orgs/nvidia/containers/l4t-pytorch/tags?version=r35.2.1-pth2.0-py3) from NVIDIA was last revised really long ago, hence i used the [pre-built docker](https://github.com/dusty-nv/jetson-inference/blob/master/docs/aux-docker.md#running-the-docker-container) image directly from the moderator in NVIDIA.
 
> [!WARNING]
> The base image `nvcr.io/nvidia/pytorch:25.06-py3` is the general NVIDIA PyTorch container built for x86. For Jetson (ARM/aarch64), you may need an L4T-specific image such as `nvcr.io/nvidia/l4t-pytorch:...` or the [dusty-nv containers](https://github.com/dusty-nv/jetson-containers). Verify the image pulls and runs correctly on your Orin Nano before proceeding.
 
> [!NOTE]
> Since we volume-mount `/home/<YOUR_USERNAME>/SUTD:/app` at runtime (see [Building And Running The Container](#building-and-running-the-container)), the `COPY . /app` line in the Dockerfile is overridden by the mount. The `COPY` is still useful for standalone runs without the volume mount, but during development, your live files come from the host, not the build-time copy.
 
```dockerfile
FROM dustynv/pytorch:2.7-r36.4.0

WORKDIR /app

RUN pip3 install --no-cache-dir jupyter

RUN apt-get update && apt-get install -y wget \
        && mkdir -p -m 755 /etc/apt/keyrings \
        && wget -nv -O /tmp/gh.gpg https://cli.github.com/packages/githubcli-archive-keyring.gpg \
        && cp /tmp/gh.gpg /etc/apt/keyrings/githubcli-archive-keyring.gpg \
        && chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
        && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" > /etc/apt/sources.list.d/github-cli.list \
        && apt-get update && apt-get install -y gh \
        && rm -rf /var/lib/apt/lists/*

COPY . /app

ENV NVIDIA_VISIBLE_DEVICES=all
ENV NVIDIA_DRIVER_CAPABILITIES=compute,utility

EXPOSE 8888

CMD ["jupyter", "notebook", "--ip=0.0.0.0", "--allow-root", "--no-browser", "--NotebookApp.token=''", , "--ServerApp.token=''", "--ServerApp.password=''"]
```
 
Building And Running The Container
---
Build the docker image using:
```bash
sudo docker build --network=host -t sutd-dfl-jetson:v4 .
```
When you need to update, just bump the version tag (v2, v3, etc.), rebuild on the one node, and redistribute. This way every node in your cluster is guaranteed to have an identical environment.

> [!WARNING]
> If you are working on multiple Jetson Devices that are connected to the same Wifi, please refer to [here](#creating-a-docker-container-build-run-and-distribute-to-other-jetson-devices) instead. Otherwise continue with the below steps. 

Verify that it work:
```bash
sudo docker run --runtime nvidia --net=host -it sutd-dfl-jetson:v2 python3 -c "import torch; print(torch.__version__); print('CUDA:', torch.cuda.is_available())"
```
Run the container with GPU support, shared network, port forwarding, and volume mounting to access your local project files from within the container:
```bash
sudo docker run --runtime nvidia --net=host -v /home/<YOUR_USERNAME>/SUTD:/app sutd-dfl-jetson:v4
```
If you want to do direct testing/troubleshooting of the docker container, use this command:
```bash
sudo docker run --runtime nvidia --net=host -it -v /home/<YOUR_USERNAME>/SUTD:/app sutd-dfl-jetson:v4 /bin/bash
```

If you want to see what docker images are on the device,
```bash
sudo docker images | grep sutd-dfl
```

You can see the docker names like this:
```bash
sudo docker ps
```
 
You can now access the Jupyter Notebook server on your Jetson or a connected computer by navigating to:
```url
http://<JETSON_IP>:8888
```


Creating a Docker Container, build, run, and distribute to other Jetson devices
---
Once done building the container, verify if it works on the build node (the Jetson that you build on)
```bash
sudo docker run --runtime nvidia --net=host -it sutd-dfl-jetson:v2 python3 -c "import torch; print(torch.__version__); print('CUDA:', torch.cuda.is_available())"
```
Save the image as a `tar` file:
```bash
sudo docker save sutd-dfl-jetson:v2 | gzip > sutd-dfl-jetson-v2.tar.gz
```
There are 3 ways of transmitting the file over to other nodes.
1. Wirelessly (Local LAN)
2. Wired Type C-to-C connection, utilising philosophy from [here only in the magical Jetson](https://www.jetson-ai-lab.com/archive/hackathon.html#physical-setup).
3. GitHub Container Registry (GHCR) — pull from anywhere, no laptop needed.

**I'd strongly encourage you to use the 2nd way because the first method makes use of `stp` to transmit files wirelessly, which is darn slow. The 2nd method uses `scp` as well, but it exposes a direct port connection from the Jetson device to the secondary device. The 3rd method is the most convenient if your Jetsons have internet access, as it requires no file transfer at all. I will introduce both methods of doing such that there are alternatives in the event one fails.**

### Transmitting wirelessly (Local LAN)
Copy the `.tar` file from the Jetson device build node to your local device. In my case, I'm using Mac.
```bash
scp <JETSON-DEVICE-NAME>@192.168.x.x:~/SUTD/sutd-dfl-jetson-v4.tar.gz .
```
Distribute to all other nodes. Create a simple bash file on your Mac/Windows (or whichever machine can SSH to all Jetsons):
```bash
#!/bin/bash
# distribute.sh
NODES=("sutdjetson2@192.168.x.x" "sutdjetson3@192.168.x.x" "sutdjetson4@192.168.x.x")
IMAGE_FILE="sutd-dfl-jetson-v4.tar.gz"

for node in "${NODES[@]}"; do
    echo ">>> Deploying to $node"
    scp $IMAGE_FILE $node:/tmp/
    ssh $node "sudo docker load < /tmp/$IMAGE_FILE && rm /tmp/$IMAGE_FILE"
    echo ">>> Done: $node"
done
```
Then spread joy and distribute the build to other nodes:
```bash
bash distribute.sh
```
Once done, the file transferred should be in `/tmp`. Move it over to `/home/SUTD/`. Once that is done, load the image first
```bash
sudo docker load < ~/SUTD/sutd-dfl-jetson-v4.tar.gz
```
Then run on every node you've transferred to:
```bash
sudo docker run --runtime nvidia --net=host -v /home/$USER/SUTD:/app sutd-dfl-jetson:v4
```
When you need to update, just bump the version tag (v2, v3, etc.), rebuild on the one node, and redistribute. This way every node in your cluster is guaranteed to have an identical environment.

One important thing — make sure all your Jetsons are on the same JetPack version (6.2.1). The r36.2.0 base image is built for that L4T family, so mixing JetPack versions across the cluster could cause issues.

### Wired Type C-to-C connection
What basically happens is that the Jetson Orin Nano creates a virtual Ethernet connection over Type-C cables. We need to check if its already up on your Jetson (which should be the case)
```bash
ifconfig usb0
#OR
ip addr show usb0
```
You should see an IP like `192.168.55.1` or `192.168.55.100` or sth similar. Then, we proceed to setup the IPv4 address if this is the first time you connect via a Type-C cable. On the Jetson,
```bash
sudo ip addr add 192.168.55.1/24 dev usb0
```
On your Mac/Windows, check if the Jetson shows up as a network interface. For Mac, go to:
> System Settings → Network and look for a new interface (often called "RNDIS" or "USB Ethernet").
If it appears, assign it a static IP:
```bash
sudo ifconfig en8 192.168.55.100 netmask 255.255.255.0
```
The interface name might differ — check which one appeared with:
```bash
ifconfig | grep -A 2 "en"
```
Look for a new `en` interface that wasn't there before plugging in the USB-C. Once done, check the connection:
```bash
ping 192.168.55.1
```
If it works well, then we can start to transmit the file over to your pc/laptop:
```bash
scp <$DEVICE_NAME>@192.168.55.1:~/sutd-dfl-jetson-v4.tar.gz .
```
Once that is done, we would want to transfer the main file over to other nodes. Again, we would need to establish connections from the laptop to the other nodes. For as many nodes you would want to transfer the file over, do the similar for above, but just do note that you would have to modify the IP address accordingly to where you're transmitting the file to and fro.

Once done, the file transferred should be in `/tmp`. Move it over to `/home/SUTD/`. Once that is done, load the image first
```bash
sudo docker load < ~/SUTD/sutd-dfl-jetson-v4.tar.gz
```
Then run on every node you've transferred to:
```bash
sudo docker run --runtime nvidia --net=host -v /home/$USER/SUTD:/app sutd-dfl-jetson:v4
```

### GitHub Container Registry (GHCR)
This method requires no file transfer between devices. The image is stored publicly on GHCR and any Jetson with internet access can pull it directly — no login required.

On the build node (one-time setup), push the image to GHCR. First, create a GitHub Personal Access Token (PAT) with write:packages, read:packages, and delete:packages scopes at [github.com/settings/tokens](https://github.com/settings/tokens). Then save it as an environment variable so it is never hardcoded:
```bash
# Add to ~/.bashrc on the build node only
export GITHUB_PAT=your_token_here
source ~/.bashrc
```

Then tag and push:
```bash
sudo docker tag sutd-dfl-jetson:v2 ghcr.io/ngzhankang/sutd-dfl-jetson:v4
echo $GITHUB_PAT | sudo docker login ghcr.io -u ngzhankang --password-stdin
sudo docker push ghcr.io/ngzhankang/sutd-dfl-jetson:v4
```

On every other node (no login needed, image is public):
```bash
sudo docker pull ghcr.io/ngzhankang/sutd-dfl-jetson:v4
```

Then run:
```bash
sudo docker run -it --runtime nvidia --net=host --dns 8.8.8.8 -v /home/$USER/SUTD:/app ghcr.io/ngzhankang/sutd-dfl-jetson:v4 jupyter notebook --ip=0.0.0.0 --allow-root --no-browser --NotebookApp.token=''
```

When you need to update, bump the version tag, rebuild on any node that has the changes, and push again. Only the pushing node needs `$GITHUB_PAT`.
```bash
sudo docker build --network=host -t sutd-dfl-jetson:v4 .
sudo docker tag sutd-dfl-jetson:v4 ghcr.io/ngzhankang/sutd-dfl-jetson:v4
echo $GITHUB_PAT | sudo docker login ghcr.io -u ngzhankang --password-stdin
sudo docker push ghcr.io/ngzhankang/sutd-dfl-jetson:v4

# On all other nodes
sudo docker pull ghcr.io/ngzhankang/sutd-dfl-jetson:v4
```

> [!NOTE]
> The GHCR method requires internet access on each Jetson. If you are operating in a fully air-gapped environment (no internet, hotspot only), use Method 1 or 2 instead.

When you need to update, just bump the version tag (v2, v3, etc.), rebuild on the one node, and redistribute. This way every node in your cluster is guaranteed to have an identical environment.

One important thing — make sure all your Jetsons are on the same JetPack version (6.2.1). The r36.2.0 base image is built for that L4T family, so mixing JetPack versions across the cluster could cause issues.


 
Configuring Project in VS Code
---
To edit the project files, or folders, simply open the entire folder in your desired IDE. In this case, we chose VSCode to develop. If you intend to edit or do some benchmarking in a Jupyter Notebook, simply copy the url provided from Docker when you build your image. See address from [here](#building-and-running-the-container).
 
In your VSCode, right-click your notebook and choose "Open With → Notebook Editor.". VS Code will either use a local kernel (if you have Python/Jupyter locally), or you can connect to your running Docker Jupyter server by specifying the appropriate URL (see the "Jupyter server: Specify URI" in the command palette).