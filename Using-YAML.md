
## YAML Setup
From a Terminal:
```bash
mkdir -p ~/disco-diffusion/configs
cp disco-diffusion/disco-diffusion-1/examples/configs/lighthouse.yml ~/disco-diffusion/configs/example.yml
```

In the Cloud IDE, navigate to `disco-diffusion/configs/example.yml`.  Make any changes you want and/or save the file as `example.yml` or something meaningful.

## Run it!
```bash
sudo docker run --rm -it \
    -v $(echo ~)/disco-diffusion/images_out:/workspace/disco-diffusion-1/images_out \
    -v $(echo ~)/disco-diffusion/init_images:/workspace/disco-diffusion-1/init_images \
    -v $(echo ~)/disco-diffusion/configs:/workspace/disco-diffusion-1/configs \
    -v $(echo ~)/disco-diffusion/models:/workspace/disco-diffusion-1/models \
    --gpus=all \
    --name="disco-diffusion" --ipc=host \
    --user $(id -u):$(id -g) \
    entmike/disco-diffusion-1 python disco.py --config_file=configs/example.yml
```

# Sequential Run

## Create a Script File

This example will create an executable script file titled `sequential-yaml-example.sh`.  Feel free to name it something else to fit your purposes.

Open a terminal window in your **Cloud IDE** and type the following:

```bash
touch ~/disco-diffusion/sequential-yaml-example.sh
chmod +x ~/disco-diffusion/sequential-yaml-example.sh
exit
```

Navigate in your Cloud IDE to the `disco-diffusion` directory.  You should have a file named `sequential-yaml-example.sh`.  Double-click it to open it up in an editor.  It should be an empty file.

## Make your sequential batch

Essentially, you will string multiple Docker run commands one after the other in one large command.  Take the following script contents and copy and paste into your script file you have open in the Cloud IDE.  This script represents a small 2 "batch" run, obviously adjusting to fit your parameters as you need:

```bash
sudo docker run --rm -it \
    -v $(echo ~)/disco-diffusion/images_out:/workspace/disco-diffusion-1/images_out \
    -v $(echo ~)/disco-diffusion/init_images:/workspace/disco-diffusion-1/init_images \
    -v $(echo ~)/disco-diffusion/configs:/workspace/disco-diffusion-1/configs \
    -v $(echo ~)/disco-diffusion/models:/workspace/disco-diffusion-1/models \
    --gpus=all \
    --name="disco-diffusion" --ipc=host \
    --user $(id -u):$(id -g) \
    entmike/disco-diffusion-1 python disco.py --config_file=configs/batch1.yml

sudo docker run --rm -it \
    -v $(echo ~)/disco-diffusion/images_out:/workspace/disco-diffusion-1/images_out \
    -v $(echo ~)/disco-diffusion/init_images:/workspace/disco-diffusion-1/init_images \
    -v $(echo ~)/disco-diffusion/configs:/workspace/disco-diffusion-1/configs \
    -v $(echo ~)/disco-diffusion/models:/workspace/disco-diffusion-1/models \
    --gpus=all \
    --name="disco-diffusion" --ipc=host \
    --user $(id -u):$(id -g) \
    entmike/disco-diffusion-1 python disco.py --config_file=configs/batch2.yml
```

## Run It!

From a Terminal, enter the following command:

```bash
~/disco-diffusion-1/sequential-yaml-example.sh
```