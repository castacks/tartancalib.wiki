## Advanced Parameters

Below is a table of advanced parameters if you'd like to have greater control over TartanCalib's algorithm.

| Advanced Parameter | Description |
| ------------------ | ----------- |
| outputMatlab                  | When selected, outputs Matlab matrix for use in BabelCalib (or similar). |
| projections                   | Choose from four possible modes: `cornerpredictor`, `pinhole`, `homography`, and `none`. `Cornerpredictor` is the autocomplete method described within the paper, and is recommended for best results. |
| debug-modes                   | Choose from 7 possible debug modes for additional debug images: `pointcloudprojection`, `pinholeprojection`, `originalprojection`, `targetpointcloud`, `individualprojections`, `reprojectionpoints` 
| fovs                          | When using pinhole projection mode, this parameter represents FOV of pinhole. This argument accepts multiple pinholes corresponding to each topic. For example, if your bag contains two topics, `/camera_0/image_raw`, and `/camera_1/image_raw`, to generate three pinholes of FOVs 30, 60, 90 for `camera_0` and one pinhole of fov 90 for `camera_1`, use `--fovs 30 60 90 --fovs 90`. Note that the number of arguments for fovs must correspond with poses and resolutions.           |
| poses                         | When using pinhole projection mode, this parameter represents pose of pinhole. As with fovs, this argument can be configured for multiple projections.          |
| resolutions                   | When using pinhole projection mode, this parameter represents resolution of pinhole. As with fovs, this argument can be configured for multiple projections. |
| min-init-corners-autocomplete | The algorithm minimally requires this number of corners for autocomplete. With values that are too small, the pose of the board might be too uncertain for accurate results. (Default: 24)|
| min-tag-size-autocomplete     | Minimum size (px) a tag has to be before being autocompleted. This ensures small tags below a certain size are excluded instead of being detected poorly and affecting calibration. (Default: 0.0)|
| correction-threshold          | Offset (px) between reprojection and detection allowed. (Default: 10.0) |
| min-resize-window-size        | Minimum window size (px) allowed during dynamic sizing. (Default: 2) |
| max-resize-window-size        | Maximum window size (px) allowed during dynamic sizing. (Default: 8) |
| symmetry-refinement           | If included, symmetry refinement, an experimental feature, will be enabled. |
| symmetry-edge-threshold       | When symmetry refinement is active, checks if detections are too close to border of pixels. (Default: 10.0) |