This is a step-by-step example of how we calibrated the front facing cameras equipped with Lensagon BF5M wide-angle lenses of our Open Research Drone using TartanCalib to obtain the results shown in our [paper](https://arxiv.org/abs/2210.02511).

## Setup
Follow setup [instructions](https://github.com/castacks/tartancalib/wiki/Installation-Instructions#docker-preferred) to clone and setup TartanCalib within Docker (preferred).

Prerequisites:
- Docker image for TartanCalib has been built. If not, please follow setup [instructions](https://github.com/castacks/tartancalib/wiki/Installation-Instructions#docker-preferred).

## Instructions
1. Download the Lensagon BF5M multi-camera dataset [here](https://tartancalib.blob.core.windows.net/test-upload/ord-6x6-sep12-500f.bag).

2. Create folder you plan to mount into Docker.
```
FOLDER=~/tartancalib_data
mkdir $FOLDER
```
3. Move Lensagon BF5M bagfile into the folder you plan to mount to Docker. 
Note: this assumes your files were downloaded into `~/Downloads`
```mv ~/Downloads/ord-6x6-sep12-500f.bag $FOLDER```

4. Create calibration board configuration file `.yaml` within the data folder.
```
cd $FOLDER && touch april_6x6.yaml
```

Copy the following text into april_6x6.yaml with your favorite text editor:
```
  target_type: 'aprilgrid'    #gridtype
  tagCols: 6                  #number of apriltags
  tagRows: 6                  #number of apriltags
  tagSize: 0.088              #size of apriltag, edge to edge [m]
  tagSpacing: 0.3             #ratio of space between tags to tagSize
                              #example: tagSize=2m, spacing=0.5m --> tagSpacing=0.25[-]
```

5. Start Docker container containing TartanCalib.
``` 
xhost +local:root
docker run -it -e "DISPLAY" -e "QT_X11_NO_MITSHM=1" \
    -v "/tmp/.X11-unix:/tmp/.X11-unix:rw" \
    -v "$FOLDER:/data" tartancalib
```

At this point, perform a sanity check to see that your data folder has been mounted properly and is available within your docker container.

```
ls /data # should show: ord-6x6-sep12-500f.bag april_6x6.yaml
```
5. Source TartanCalib workspace.
```
source /catkin_ws/devel/setup.bash
```

5. Run TartanCalib on the dataset.
```
rosrun kalibr tartan_calibrate \
--bag /data/ord-6x6-sep12-500f.bag \
--target /data/april_6x6.yaml \
--topics  /camera_0/image_raw /camera_1/image_raw \
--models ds-none ds-none \
--dont-show-report \
--save_dir /data/
```
## Output
Your calibration results will be output to `/data/`
```
ls /data # should show: april_6x6.yaml  ord-6x6-sep12-500f.bag  log.pkl  log0-camchain.yaml  log0-results-cam.txt  log1-camchain.yaml  log1-report-cam.pdf  log1-results-cam.txt
```
