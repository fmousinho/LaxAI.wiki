# Tracker Studies

One of the big challenges in this program is to maintain playing tracking consistency after camera PTZ and/or player occlusion. We will try different parameters with a single video file and document the results. If we encounter a good combination, we will try different files and perhaps automate the comparison.

## 1. Default Settings

### Settings: 
* Detector: RF-DETERBase
* Tracker: ByteTrack
  * track_activation_threshold = 0.25,
  * lost_track_buffer = 30,
  * minimum_matching_threshold=0.8,
  * minimum_consecutive_frames=1
* No smoother
* No camera compensation

### Observations:
Fast reaction to PTZ. \
Poor performance for tracking consistency. \
No artifacts.

