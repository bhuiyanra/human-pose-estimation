# Human Pose Estimation & Tracking from Video using MediaPipe

## Project Overview
This project demonstrates how to perform human pose estimation on video files using [Google MediaPipe Pose](https://developers.google.com/mediapipe/solutions/vision/pose_landmarker).  
It reads a video, detects 33 human body landmarks per frame, overlays them on the video, and saves the keypoints as a PyTorch tensor for further analysis.  

---

## What You Will Learn
By exploring this project, you will learn how to:
- Download and use YouTube videos as input for pose estimation.
- Read and process video frames with `imageio` and `OpenCV`.
- Extract human body landmarks (33 joints) with MediaPipe Pose.
- Visualize pose skeletons on top of video frames.
- Save pose keypoints as tensors for deep learning tasks.
- Perform video compressing while saving processed outputs.
- Build a complete workflow from raw video to pose overlay to structured dataset.

---

## Tech Stack
- Python 3.12
- [MediaPipe](https://github.com/google/mediapipe) (pose estimation)
- [OpenCV](https://opencv.org/) (video processing)
- [ImageIO](https://imageio.readthedocs.io/) (video reading)
- [PyTorch](https://pytorch.org/) (tensor handling)
- [tqdm](https://tqdm.github.io/) (progress bar)

---

## Example Workflow
1. Load an input video.  
2. Detect human pose landmarks frame by frame.  
3. Draw pose skeletons and save an overlay video.  
4. Save all landmark coordinates into a `.pt` file.  

---

## Output
- Overlay Video: same video with human pose drawn.  
- Pose Tensor (`.pt`): shape `(frames, 33, 4)`  
  - Each landmark contains: `x`, `y`, `z`, `visibility`.  
