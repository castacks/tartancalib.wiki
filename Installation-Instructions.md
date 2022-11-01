## Installation
### Docker (Preferred)
To use the Dockerfiles provided in this repository, ensure that you have [Docker](https://docs.docker.com/get-docker/) installed on your system.

1. Clone and build docker image
        
        git clone https://github.com/castacks/tartancalib
        cd tartancalib
        docker build -t tartancalib -f Dockerfile_ros1_20_04 .

2. Mount data folder and share xhost within container for GUI. For more information, read the [ROS wiki](http://wiki.ros.org/docker/Tutorials/GUI) on Docker.
        
        FOLDER=/path/to/your/data/on/host
        xhost +local:root
        docker run -it -e "DISPLAY" -e "QT_X11_NO_MITSHM=1" \
            -v "/tmp/.X11-unix:/tmp/.X11-unix:rw" \
            -v "$FOLDER:/data" tartancalib

3. When in the Docker container, follow the [Usage](#usage) section of this readme to run calibration commands.

### Local Installation
TartanCalib and Kalibr are integrated within ROS. Ensure that you have ROS installed within your system.
- Ubuntu 16.04 ROS 1 [Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)
- Ubuntu 18.04 ROS 1 [Melodic](http://wiki.ros.org/melodic/Installation/Ubuntu)
- Ubuntu 20.04 ROS 1 [Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu)

1. Install dependencies required for TartanCalib.

Ubuntu 16

        sudo apt-get update && apt-get install -y \
        git wget autoconf automake \
        python2.7-dev python-pip python-scipy python-matplotlib \
        ipython python-wxgtk3.0 python-tk python-igraph \
        libeigen3-dev libboost-all-dev libsuitesparse-dev \
        doxygen \
        libopencv-dev \
        libpoco-dev libtbb-dev libblas-dev liblapack-dev libv4l-dev \
        python-catkin-tools     

Ubuntu 18

        sudo apt-get update && apt-get install -y \
        git wget autoconf automake nano \
        python3-dev python-pip python-scipy python-matplotlib \
        ipython python-wxgtk4.0 python-tk python-igraph \
        libeigen3-dev libboost-all-dev libsuitesparse-dev \
        doxygen \
        libopencv-dev \
        libpoco-dev libtbb-dev libblas-dev liblapack-dev libv4l-dev \
        python-catkin-tools


Ubuntu 20

        sudo apt-get update && apt-get install -y \
        git wget autoconf automake nano \
        python3-dev python3-pip python3-scipy python3-matplotlib \
        ipython3 python3-wxgtk4.0 python3-tk python3-igraph \
        libeigen3-dev libboost-all-dev libsuitesparse-dev \
        doxygen \
        libopencv-dev \
        libpoco-dev libtbb-dev libblas-dev liblapack-dev libv4l-dev \
        python3-catkin-tools python3-osrf-pycommon

2. Clone and build repository

        mkdir ~/tartan_ws && cd ~/tartan_ws
        mkdir src && cd src
        git clone https://github.com/castacks/tartancalib
        cd ..
        export ROS1_DISTRO=noetic # kinetic=16.04, melodic=18.04, noetic=20.04
        source /opt/ros/$ROS1_DISTRO/setup.bash
        catkin init
        catkin config --extend /opt/ros/$ROS1_DISTRO
        catkin config --merge-devel # Necessary for catkin_tools >= 0.4.
        catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release
        catkin build

3. Source catkin workspace
        
        cd ~/tartan_ws && source devel/setup.bash
