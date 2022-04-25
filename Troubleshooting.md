# Troubleshooting a GPU Instance

## Unresponsive GPU Instance Session
If you believe that your GPU Instance has become non-responsive, you can hard restart it.

  1. Visit the [Lambda Labs GPU Instances](https://lambdalabs.com/cloud/dashboard/instances) page.
  2. Checkmark the instance that you want to terminate, and then click the **Restart** button at the top-right of the page.

## Problem starting a batch

- **Example Problem:**

  ```
  Unable to find image 'disco-diffusion:5.1' locally
  docker: Error response from daemon: pull access denied for disco-diffusion, repository does not exist or may require 'docker login': denied: requested access to the resource is denied.
  ```

  **Resolution:**
  This means the disco-diffusion Docker image is missing.  This usually means that your persisted Docker files have not been mounted to `~/disco-diffusion/docker.img`.  Review the steps under *Set up your Environment* in the [Starting up your GPU Instance](https://github.com/entmike/dd-lambda-labs/wiki/Starting-up-your-GPU-Instance) document.

