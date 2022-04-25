# Troubleshooting a GPU Instance

## Unresponsive GPU Instance Session
If you believe that your GPU Instance has become non-responsive, you can hard restart it.

  1. Visit the [Lambda Labs GPU Instances](https://lambdalabs.com/cloud/dashboard/instances) page.
  2. Checkmark the instance that you want to terminate, and then click the **Restart** button at the top-right of the page.

## Problems starting batches

- **Unable to find image `disco-diffusion`**

  *Example:*
  ```
  Unable to find image 'disco-diffusion:5.1' locally
  docker: Error response from daemon: pull access denied for disco-diffusion, repository does not exist or may require 'docker login': denied: requested access to the resource is denied.
  ```

  **Resolution:**

  This means the disco-diffusion Docker image is missing.  This usually means that your persisted Docker files have not been mounted to `~/disco-diffusion/docker.img`.  Review the steps under *Set up your Environment* in the [Starting up your GPU Instance](https://github.com/entmike/dd-lambda-labs/wiki/Starting-up-your-GPU-Instance) document.

- **`disco-diffusion` already in use by container...**
  
  *Example:*
  ```
  docker: Error response from daemon: Conflict. The container name "/disco-diffusion" is already in use by container "6c1c6ce3a92f2d46380b667007378a1acb9704979b0e8bed28385a8a913e0c57". You have to remove (or rename) that container to be able to reuse that name.
  See 'docker run --help'.
  ```
  **Resolution:**
  
  This means a Docker container with the name `disco-diffusion` is already running.  Options to resolve are:

  - Wait for the running Docker process to complete.
  - Kill the Docker process in the Terminal by either:
    - Pressing **Control+C** in the Terminal tab that it is currently running
    - If you cannot get back to the Terminal, open a new Terminal and type:
    ```bash
    docker stop disco-diffusion
    ```
  - If you are running multiple parallel runs, make your `--name="disco-diffusion"` section of your docker command unique, such as `--name="disco-diffusion-2"` for example.