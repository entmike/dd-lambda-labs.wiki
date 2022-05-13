# Prerequisites

STOP: Make sure you have completed the initial steps outlined in [First Time Setup](https://github.com/entmike/dd-lambda-labs/wiki/First-Time-Setup) before continuing.

## Set up the GPU Instance

  Like last time, you will need to follow the same steps that you did during your initial build each time you want to run a workload.  Again, note that the "meter is running" once launched, and will continue to run until terminated.

  1. Visit the [Lambda Labs GPU Instances](https://lambdalabs.com/cloud/dashboard/instances) page.
  2. Click **Launch Instance**
  3. Select the **1x A6000 (48 GB)** option.  ($1.45/hr at the time of this writing.)
  4. For SSH key, select the SSH key you created.
  5. For filesystem, select the `disco-diffusion` filesystem you created.
  6. Click **Launch**.
  7. Read the EULA and click **I agree to the above.**


  ## Set up your Environment

  This will allow us to restore the image we built previously in persistent filesystem, dramatically saving time by avoiding a rebuild or pull from a Docker registry.

  1. In the **Cloud IDE** (aka Jupyter), click **Terminal** in the Launcher tab.  This will open a terminal session in your GPU Instance.

  2. To make Docker work with the GPU and switch back to our persistent disk for Docker, run the following commands:

     ```bash
     sudo systemctl stop docker
     sudo umount /var/lib/docker
     sudo apt install -y nvidia-container-toolkit
     ```

  3. Next, run these:
     ```
     sudo systemctl stop docker
     sudo mv /var/lib/docker /var/lib/olddocker
     sudo mkdir /var/lib/docker
     sudo mount -o loop /home/ubuntu/disco-diffusion/docker.img /var/lib/docker
     sudo systemctl start docker
     sudo docker images
     ```
   
  4. (Optional) Confirm that your previously built images are still present by typing `sudo docker images`.  You should see something like this:

     ```bash
     REPOSITORY               TAG         IMAGE ID       CREATED          SIZE
     disco-diffusion          5.1         f2e41f2eb0c8   28 minutes ago   25.1GB
     disco-diffusion-prep     5.1         b325f54b06eb   36 minutes ago   24.7GB
     nvcr.io/nvidia/pytorch   21.08-py3   9f34357dd551   8 months ago     12.7GB
     ```
     
## Running a test command:

(Optional) Running the follow command serves as a sanity check to ensure that your environment is up and running.  If you get to the point of seeing a progress bar for the batch, you can kill the process by pressing **Control+C**.

   ```bash
     sudo docker run --rm -it \
       -v $(echo ~)/disco-diffusion/images_out:/workspace/disco-diffusion-1/images_out \
       -v $(echo ~)/disco-diffusion/init_images:/workspace/disco-diffusion-1/init_images \
       -v $(echo ~)/disco-diffusion/configs:/workspace/disco-diffusion-1/configs \
       -v $(echo ~)/disco-diffusion/models:/workspace/disco-diffusion-1/models \
       --gpus=all \
       --name="disco-diffusion" --ipc=host \
       --user $(id -u):$(id -g) \
       -e text_prompts='{"0":["cybernetic organism, artstation, Art by Beksinski, unreal engine"]}' \
       -e display_rate=5 \
       -e steps=50 \
       entmike/disco-diffusion-1 python disco.py
   ```
     
 ## Cleanly Terminating your GPU Instance

Once you are done with your workloads, as as a reminder, it is important that you unmount your Docker volume and do a clean shutdown to avoid file corruption for your next Docker launch session.

  1. In the **Cloud IDE** (aka Jupyter), click **Terminal** in the Launcher tab.  Type the following:

     ```bash
     sudo systemctl stop docker
     sudo umount /var/lib/docker
     sudo shutdown now
     ```
     
  2. Visit the [Lambda Labs GPU Instances](https://lambdalabs.com/cloud/dashboard/instances) page.
  3. Checkmark the instance that you want to terminate, and then click the **Terminate** button at the top-right of the page.
