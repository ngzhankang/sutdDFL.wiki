Contents
---
1. [Clone repo into work directory of Docker](#clone-repo-into-work-directory-of-docker)


Clone repo into work directory of Docker
---
Once done with the base setup from the previous segment, we can now proceed proper. Actually not quite. We first need to get into Jupyter notebook environment on the browser. This will be our main workplace for future implementations.

Upon running the docker container, simply go to your browser and access the Jupyter environment. (The `'` is intentional don't worry)
```url
http://<JETSON_IP_ADDRESS>:8888/?token='
```
You should be able to access the Jupyter interface if your browser does not blocks pop-ups. Once done, clone the repository to the current directory you are in. At the top right corner of the Jupyter landing page, click on the dropdown labelled as "New", then click on "Terminal".
<img width="1297" height="405" alt="image" src="https://github.com/user-attachments/assets/464baeef-f1ed-4a10-b970-7bd809d645f5" />
You should have a new window that pops out with the terminal. Clone this repository over there.
```bash
git clone 
```
