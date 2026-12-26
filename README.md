# elegoo_src_ros2_ws

![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-22314e?logo=ros)
![Docker](https://img.shields.io/badge/Docker-host%20network-blue?logo=docker)
![License](https://img.shields.io/badge/License-MIT-green)

Docker wrapper workspace for the ELEGOO Smart Robot Car ROS 2 stack. Provides a reproducible ROS 2 Jazzy environment (`ros:jazzy-ros-base`) with host networking, so nodes on the robot's Wi-Fi bridge work unchanged inside the container.

## Quick start (Docker)

```bash
make docker-build   # build the image
make docker-run     # run container "elegoo_ros2" (host network, interactive)
```

Inside the container:

```bash
source /opt/ros/jazzy/setup.bash
source /elegoo_src_ros2_ws/install/setup.bash
scripts/setup.sh    # launches the camera pipeline (pub_cam.py)
```

| Make target | Action |
|---|---|
| `docker-build` | Build image `elegoo_src_ros2_ws` |
| `docker-run` | Recreate and run the container interactively |
| `docker-shell` | Run the container with `/bin/bash` |
| `docker-stop` | Stop the container |
| `docker-clean` | Remove images |

## Native build (no Docker)

The validated workflow on a Raspberry Pi 5 (Ubuntu 24.04 + ROS 2 Jazzy) clones the three packages side by side and builds with `--paths`:

```bash
colcon build --symlink-install \
  --paths ../elegoo_src_ros2_interfaces ../elegoo_src_ros2
source install/setup.bash
```

Extra Python dependencies: `scipy`, `opencv`, `filterpy`, `ahrs` (see `requirements.txt`; `scipy` is not in the Docker image by default).

## Layout

| Path | Contents |
|---|---|
| `Dockerfile` | `ros:jazzy-ros-base` image definition |
| `Makefile` | Container lifecycle targets |
| `scripts/setup.sh` | Container entry helper: sources ROS + workspace, launches `pub_cam.py` |
| `src/` | Package submodule slots (`elegoo_src_ros2`, `elegoo_src_ros2_interfaces`) |
| `espcam_calib_params.mat` | Camera calibration (MATLAB struct: K, distortion) read by the camera-info node |
| `requirements.txt` | Extra Python dependencies |

## Companion repositories

- [`elegoo_src_base`](https://github.com/koh43/elegoo_src_base) — Uno + ESP32-S3 firmware
- [`elegoo_src_ros2`](https://github.com/koh43/elegoo_src_ros2) — ROS 2 nodes
- [`elegoo_src_ros2_interfaces`](https://github.com/koh43/elegoo_src_ros2_interfaces) — custom messages

## License

MIT — see [LICENSE](LICENSE).
