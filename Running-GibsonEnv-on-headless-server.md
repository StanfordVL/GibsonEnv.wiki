- How to run GibsonEnv in headless mode if I have X server running?

- Follow these steps:

  0. First run `xhost +local:root` on your host machine to enable display. You may need to run `export DISPLAY=:0.0` 
  1. Install nvidia-docker2 dependencies following the starter guide.
  2. Use `openssl req -new -x509 -days 365 -nodes -out self.pem -keyout self.pem` create `self.pem` file
  3. Pull from `xf1280/gibson_server:0.3.1` (recommended) or `docker build -f Dockerfile_server -t gibson_server .` use the `Dockerfile_server` to build a new docker image that support virtualgl and turbovnc
  4. `docker run --runtime=nvidia -ti --rm -e DISPLAY -v /tmp/.X11-unix/X0:/tmp/.X11-unix/X0 -v <host path to dataset folder>:/root/mount/gibson/gibson/assets/dataset -p 5901:5901 gibson_server`
in docker terminal, start `/opt/websockify/run 5901 --web=/opt/noVNC --wrap-mode=ignore -- vncserver :1 -securitytypes otp -otp -noxstartup` in background, potentially with `tmux`
  5. Run gibson with `DISPLAY=:1 vglrun python <gibson example or training>`
  6. Visit your `host:5901` and type in one time password to see the GUI.

- How to run GibsonEnv in headless mode if I don't have X server running?
- Follow these steps:
  1. Build your own docker image or pull from `xf1280/gibson:0.3.1`. 
  2. Run with ```
docker run --runtime=nvidia -ti --rm -p 5001:5001 -v <host path to dataset folder>:/root/mount/gibson/gibson/assets/dataset gibson 
``` Note that we don't need to set `DISPLAY` variable and pass `/tmp/.X11-unix/X0` to container anymore, but we open 5001 port for visualization.
  3. In docker image, change the configuration file, set `display_ui` to `false` and `mode` to `headless`.
  4. open `tmux`, in one tab, run `python <the gibson file you want to run`; in another tab run `python gibson/utils/web_ui.py 5552`.
  5. See the rendering in `host:5001`