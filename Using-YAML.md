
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
    -v $(echo ~)/disco-diffusion/images_out:/workspace/code/images_out \
    -v $(echo ~)/disco-diffusion/init_images:/workspace/code/init_images \
    -v $(echo ~)/disco-diffusion/configs:/workspace/code/configs \
    --gpus=all \
    --name="disco-diffusion" --ipc=host \
    --user $(id -u):$(id -g) \
    disco-diffusion:5.1 python disco-diffusion-1/disco.py --config_file=configs/example.yml
```