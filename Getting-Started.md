Contents
---
1. [Our Specs](#our-specs)
2. [Setting up NVIDIA Jetson Orin Nano Dev Kit with only microSD](#setting-up-nvidia-jetson-orin-nano-dev-kit-with-only-microsd)
3. [Setting up Docker to store experiments](#setting-up-docker-to-store-experiments)


Our Specs
---
- NVIDIA Jetson Orin Nano Dev Kit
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

