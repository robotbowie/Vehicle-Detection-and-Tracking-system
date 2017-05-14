# Vehicle Detection and Tracking

Maintained by Robert.

This Python project processes front-facing road footage. A convolutional neural network detects vehicles, and the pipeline combines detections across frames to stabilize the bounding boxes. A lane overlay shows the estimated driving lane.

## Driving demo



<video controls preload="metadata" src="./project_video_out_2017_5_14_4_19_0.mp4"></video>

[Open the full driving video (MP4)](./project_video_out_2017_5_14_4_19_0.mp4)

## Implementation

[detector.py](detector.py) processes video frames and writes the annotated movie. The [technical write-up](writeup.md) explains how the model was trained, how the detection regions are selected, and how predictions become bounding boxes.
