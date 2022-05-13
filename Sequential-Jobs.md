# Prerequisites

  - Start up your GPU Instance as described in [this document](https://github.com/entmike/dd-lambda-labs/wiki/Starting-up-your-GPU-Instance) through the  **Setting up your Environment** section.

# Create a Script File

This example will create an executable script file titled `sequential-example.sh`.  Feel free to name it something else to fit your purposes.

Open a terminal window in your **Cloud IDE** and type the following:

```bash
touch ~/disco-diffusion/sequential-example.sh
chmod +x ~/disco-diffusion/sequential-example.sh
exit
```

Navigate in your Cloud IDE to the `disco-diffusion` directory.  You should have a file named `sequential-example.sh`.  Double-click it to open it up in an editor.  It should be an empty file.

# Make your sequential batch

Essentially, you will string multiple Docker run commands one after the other in one large command.  Take the following script contents and copy and paste into your script file you have open in the Cloud IDE.  This script represents a small 2 "batch" run, obviously adjusting to fit your parameters as you need:

```sh
# Batch 1
 sudo docker run --rm -it \
    -v $(echo ~)/disco-diffusion/images_out:/workspace/disco-diffusion-1/images_out \
    -v $(echo ~)/disco-diffusion/init_images:/workspace/disco-diffusion-1/init_images \
    -v $(echo ~)/disco-diffusion/configs:/workspace/disco-diffusion-1/configs \
    -v $(echo ~)/disco-diffusion/models:/workspace/disco-diffusion-1/models \
    --gpus=all \
    --name="disco-diffusion" --ipc=host \
    --user $(id -u):$(id -g) \
    -e batch_name='"Batch 1"' \
    -e cuda_device='"cuda:0"' \
    -e width_height='[192,128]' \
    -e steps=50 \
    -e n_batches=2 \
    -e set_seed=8675309 \
    -e text_prompts='{"0":["peter piper, picking a peck, pickled peppers"]}' \
    -e display_rate=5 \
    -e steps=50 \
    entmike/disco-diffusion-1 python disco.py

# Batch 2
 sudo docker run --rm -it \
    -v $(echo ~)/disco-diffusion/images_out:/workspace/disco-diffusion-1/images_out \
    -v $(echo ~)/disco-diffusion/init_images:/workspace/disco-diffusion-1/init_images \
    -v $(echo ~)/disco-diffusion/configs:/workspace/disco-diffusion-1/configs \
    -v $(echo ~)/disco-diffusion/models:/workspace/disco-diffusion-1/models \
    --gpus=all \
    --name="disco-diffusion" --ipc=host \
    --user $(id -u):$(id -g) \
    -e batch_name='"Batch 2"' \
    -e cuda_device='"cuda:0"' \
    -e width_height='[192,128]' \
    -e steps=50 \
    -e n_batches=2 \
    -e set_seed=8675309 \
    -e text_prompts='{"0":["she sells sea shells, by the sea shore"]}' \
    -e display_rate=5 \
    -e steps=50 \
    entmike/disco-diffusion-1 python disco.py
```

# Run your script

Open a terminal window in your **Cloud IDE** and type the following:

```bash
~/disco-diffusion/sequential-example.sh
```

Barring any typos, the script should start running at this point.  It will execute each docker run task one after the other until completed.