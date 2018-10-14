Here are the steps to run gibson on GCP, 

### Provisioning
Use a similar configuration as the following to create a virtual machine, choose K80, P100 or V100 GPU. I choose `c1-deeplearning-pytorch-0-4-cu92-20181009` image because it has CUDA and nvidia-docker already installed so requires minimal setup. 

![](https://github.com/StanfordVL/GibsonEnv/blob/dev/misc/template.png?raw=true)

### Setup
1. Install nvidia-driver:
![](https://github.com/StanfordVL/GibsonEnv/blob/dev/misc/nvidia-driver.png?raw=true)

2. Setup firewall rules to allow traffic (the web UI uses flask, the port is configurable)
![](https://github.com/StanfordVL/GibsonEnv/blob/dev/misc/firewall.png?raw=true)

3. Download dataset and pull gibson docker:

```bash
wget https://storage.googleapis.com/gibsonassets/dataset.tar.gz
tar -zxf dataset.tar.gz
docker pull xf1280/gibson:0.3.1
```

### Running

`docker run --runtime=nvidia -ti -v <dataset root>:/root/mount/gibson/gibson/assets/data
set -p 5001:5001 xf1280/gibson:0.3.1`

In docker container, open `tmux` and run `python examples/demo/benchmark_fps.py` in one tab and `python gibson/utils/web_ui.py` in another.

To order to use web UI, you would need to change `mode` into `web_ui` in yaml file.

You should be visit `gcp-external-ip:5001` to see the web UI rendered.
![](https://github.com/StanfordVL/GibsonEnv/blob/dev/misc/webui.gif?raw=true)
