As code changes and enhancements are done at the https://github.com/entmike/disco-diffusion-1 repo, you will want to rebuild your Docker image in order to take advantage of new features or bug fixes.  This page explains the process to rebuild the docker image quickly.

# Prerequisites

STOP: Make sure you have completed the initial steps outlined in [First Time Setup](https://github.com/entmike/dd-lambda-labs/wiki/First-Time-Setup) before continuing.  Also make sure your Docker daemon has its filesystem pointed to your persistent disk image as documented in [Set up your Environment](https://github.com/entmike/dd-lambda-labs/wiki/Starting-up-your-GPU-Instance#set-up-your-environment).

```bash
cd ~/disco-diffusion/disco-diffusion-1
git pull
```
You will see any repo changes come across like this:

```git
remote: Enumerating objects: 162, done.
remote: Counting objects: 100% (162/162), done.
remote: Compressing objects: 100% (101/101), done.
remote: Total 162 (delta 89), reused 119 (delta 50), pack-reused 0
Receiving objects: 100% (162/162), 105.80 KiB | 976.00 KiB/s, done.
Resolving deltas: 100% (89/89), completed with 4 local objects.
From https://github.com/entmike/disco-diffusion-1
   151d618..ddf74c9  main       -> origin/main
Updating 151d618..ddf74c9
Fast-forward
 .gitignore                        |    8 +
 README.md                         |   51 ++-
 dd.py                             | 1661 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++---------------
 dd_args.py                        |  177 ++++++++++
 disco.py                          | 1463 ++++++++++++++--------------------------------------------------------------
 disco_xform_utils.py              |  127 ++++---
 docker/README.md                  |    4 +-
 docker/main/Dockerfile            |   24 +-
 docker/prep/Dockerfile            |    5 +-
 examples/configs/lighthouse.yml   |   95 +++++
 examples/docker/disco-file.sh     |   17 +
 examples/docker/disco.sh          |   17 +
 examples/{ => docker}/unittest.sh |    1 +
 examples/linux/configfile.sh      |    2 +
 examples/linux/simple.sh          |    2 +
 examples/local/README.md          |    1 +
 pyproject.toml                    |    2 +
 requirements.txt                  |  108 ++++++
 sliceimage.py                     |   30 +-
 19 files changed, 2268 insertions(+), 1527 deletions(-)
 create mode 100644 dd_args.py
 create mode 100644 examples/configs/lighthouse.yml
 create mode 100755 examples/docker/disco-file.sh
 create mode 100755 examples/docker/disco.sh
 rename examples/{ => docker}/unittest.sh (99%)
 create mode 100755 examples/linux/configfile.sh
 create mode 100755 examples/linux/simple.sh
 create mode 100644 examples/local/README.md
 create mode 100644 pyproject.toml
 create mode 100644 requirements.txt
```
## Rebuilding just the code
Usually, only the code layer needs a rebuild as code changes happen.  Follow these steps to just rebuild that.

Go to `docker/main` and rebuild `disco-diffusion` image:

```bash
cd ~/disco-diffusion/disco-diffusion-1/docker/main
sudo docker build -t disco-diffusion:5.1 .
```

## Rebuilding Everything
⚠️ STOP ⚠️
You only need to do this if:

- You've managed to mess up your Docker image or filesystem or just want to start all the way from scratch.
- A new model gets released and you know that the `prep` layer needs to be rebuilt.

Be warned this takes a while to rebuild, so only do it if you need to.

```bash
sudo docker image rm disco-diffusion-prep:5.1
sudo docker image rm disco-diffusion:5.1
cd ~/disco-diffusion/disco-diffusion-1/docker/prep
sudo docker build -t disco-diffusion-prep:5.1 .
cd ~/disco-diffusion/disco-diffusion-1/docker/main
sudo docker build -t disco-diffusion:5.1 .
```

## Running a test command:

(Optional) Running the follow command serves as a sanity check to ensure that your environment is up and running.  If you get to the point of seeing a progress bar for the batch, you can kill the process by pressing **Control+C**.

   ```bash
   sudo docker run --rm -it \
     -v $(echo ~)/disco-diffusion/images_out:/workspace/code/images_out \
     -v $(echo ~)/disco-diffusion/init_images:/workspace/code/init_images \
     --gpus=all \
     --name="disco-diffusion" --ipc=host \
     --user $(id -u):$(id -g) \
     -e text_prompts='{"0":["cybernetic organism, artstation, Art by Beksinski, unreal engine"]}' \
     -e display_rate=5 \
     -e steps=50 \
     disco-diffusion:5.1 python disco-diffusion-1/disco.py
   ```
The docker process should look something similar to this:
   ```
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 470.103.01   Driver Version: 470.103.01   CUDA Version: 11.4     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  NVIDIA RTX A6000    On   | 00000000:06:00.0 Off |                  Off |
| 30%   35C    P8    17W / 300W |      3MiB / 48685MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+
                                                                               
+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+

Using device: cuda:0
🌱 Randomly using seed: 330609176
💻 Starting Run: TimeToDisco(2) at frame 0
Prepping models...
🤖 Loading model 'ViT-B/32'...
🤖 Loading model 'ViT-B/16'...
🤖 Loading model 'RN50'...
🤖 Loading secondary model...
🤖 Loading LPIPS...
🌱 Seed used: 330609176
Frame 0 📝 Prompt: ['cybernetic organism, artstation, Art by Beksinski, unreal engine']
Batches:   0%|          | 0/50 [00:00<?, ?it/s]
100%|███████████████████████████████████████████████████████████████████████████████| 40/40 [01:10<00:00,  1.76s/it]
Batches:   0%|          | 0/50 [00:00<?, ?it/s]
 60%|███████████████████████████████████████████████▍                               | 24/40 [00:40<00:27,  1.69s/it]
```
You may press **Control+C** at this point to kill the test job.

## Taking a backup
After confirming that your rebuild is working, it never hurts to take a quick backup of your Docker disk persistence, in the event that you want to quickly recover if something bad happens to `docker.img`.

```bash
sudo systemctl stop docker
sudo umount /var/lib/docker
sudo cp /home/ubuntu/disco-diffusion/docker.img /home/ubuntu/disco-diffusion/docker-backup.img
```
If you plan on running some batches after your backup, just type this and you are back in business:
```bash
sudo mount -o loop /home/ubuntu/disco-diffusion/docker.img /var/lib/docker   
sudo systemctl start docker
```