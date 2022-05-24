# Prerequisites

  - A RunPod account
  - Money

## Setup

1. Visit the [RunPod Website](https://runpod.io/).
2. Click 'Secure Cloud'
3. You will be presented with different machine types.  Select the desired type, and click **Select**.
4. Under **Select a Template**, choose **Custom Container**
5. For **Container Disk**, leave at `40GB`
6. For **Volume Disk**, change to `50GB`
7. Next, click **Customize Deployment**
8. For **Docker Image Name**, change to `entmike/disco-diffusion-1`
9. For **Pod Name**, call it whatever you want.
10. For **Docker Command**, change to `jupyter lab --allow-root --no-browser --port=8888 --ip=* --ServerApp.token=$JUPYTER_PASSWORD --ServerApp.allow_origin=* --ServerApp.preferred_dir=/workspace &`
11. For **Expose HTTP Port**, change to `8888`
12. For **Expose TCP Port**, change to `80`
13. Click **Ok**
14. Click **Continue**
15. Click **Deploy Spot** or **Deploy On-Demand** depending on your preference.
16. A modal popup will appear, click **My Pods**
17. Click **Logs** to bring up the Container Logs and System Logs.  You should see some output that ends like this example:

    ```log
    2022-05-21T21:39:17.374136158Z [I 21:39:17.374 LabApp] http://hostname:8888/?token=190b990bc7de08b2375d4c97428d0e956a1d327d8066e8d9
    2022-05-21T21:39:17.374167186Z [I 21:39:17.374 LabApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
    2022-05-21T21:39:17.378755369Z [C 21:39:17.378 LabApp] 
    2022-05-21T21:39:17.378773227Z     
    2022-05-21T21:39:17.378779556Z     To access the notebook, open this file in a browser:
    2022-05-21T21:39:17.378784196Z         file:///home/disco/.local/share/jupyter/runtime/nbserver-1-open.html
    2022-05-21T21:39:17.378788687Z     Or copy and paste this URL:
    2022-05-21T21:39:17.378792737Z         http://hostname:8888/?token=190b990bc7de08b2375d4c97428d0e956a1d327d8066e8d9
    ```

    Copy the **token** you see at the end of the URL in the log (e.g. `190b990bc7de08b2375d4c97428d0e956a1d327d8066e8d9` in the example above.)

18. Close the logs window.
19. Click **Connect**
20. Click **Connect via HTTP**
21. You will be prompted to enter your token.  Paste the token in and press **Enter**
22. You are now in Jupyter Notebook within the RunPod Docker Container `entmike/disco-diffusion-1`!  Things may look familiar to you.

## Notes

Unlike the Lambda Labs guide, at this point you do NOT have to type `sudo docker ...` commands.  All commands simply begin with `python discord.py` followed by any command-line arguments you wish to pass (or `--config_file=path/to/your/config.yaml`) for YAML args.