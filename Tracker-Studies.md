# Tracker Studies

One of the big challenges in this program is to maintain playing tracking consistency after camera PTZ and/or player occlusion. We will try different parameters with a single video file and document the results. If we encounter a good combination, we will try different files and perhaps automate the comparison.

## 1. Default Settings
### Settings: 
* Detector: RF-DETERBase
* Tracker: ByteTrack
  * track_activation_threshold = 0.25
  * lost_track_buffer = 30
  * minimum_matching_threshold=0.8,
  * minimum_consecutive_frames=1
* No smoother
* No camera compensation
### Observations:
Fast reaction to PTZ. \
Poor performance for tracking consistency. \
No artifacts.

## 2. Tracking: High Activation Threshold
### Settings:
* Tracker: ByteTrack
  * **track_activation_threshold = 0.5**
  * lost_track_buffer = 30
  * minimum_matching_threshold=0.8
  * minimum_consecutive_frames=1
* No smoother
* No camera compensation
### Observations:
No difference in PTZ reaction.  \
Very slightly better tracking consistency.  \
No artifacts.  \
Slightly poorer detection drawing.  \

## 3. Tracking: Low Activation Threshold 
### Settings:
* Tracker: ByteTrack
  * **track_activation_threshold = 0.1**
  * lost_track_buffer = 30
  * minimum_matching_threshold=0.8
  * minimum_consecutive_frames=1
* No smoother
* No camera compensation
### Observations:
No difference in PTZ reaction.  \
Slightly poorer tracking consistency.  \
No artifacts.  \
Better drawing.

## 4. Tracking: High Lost Track Buffer
### Settings:
* Tracker: ByteTrack
  * track_activation_threshold = 0.25
  * **lost_track_buffer = 100**
  * minimum_matching_threshold=0.8
  * minimum_consecutive_frames=1
* No smoother
* No camera compensation
### Observations:
Same as #3.

## 5. Tracking: Low Lost Track Buffer
### Settings:
* Tracker: ByteTrack
  * track_activation_threshold = 0.25
  * **lost_track_buffer = 5**
  * minimum_matching_threshold=0.8
  * minimum_consecutive_frames=1
* No smoother
* No camera compensation\
### Observations:
Same as #3 and #4.

## 6. Tracking: High Matching Threshold
### Settings:
* Tracker: ByteTrack
  * track_activation_threshold = 0.25
  * lost_track_buffer = 30
  * **minimum_matching_threshold=0.95**
  * minimum_consecutive_frames=1
* No smoother
* No camera compensation

### Observations:
No difference in PTZ reaction.  \
Better tracking consistency.  \
No artifacts.  \
Better drawing.

## 7. Tracking: Low Matching Threshold
### Settings:
* Tracker: ByteTrack
  * track_activation_threshold = 0.25
  * lost_track_buffer = 30
  * **minimum_matching_threshold=0.5**
  * minimum_consecutive_frames=1
* No smoother
* No camera compensation
### Observations:
Much poorer tracking consistency.

## 8. Tracking: High Consecutive Frames
### Settings:
* Tracker: ByteTrack
  * track_activation_threshold = 0.25
  * lost_track_buffer = 30
  * minimum_matching_threshold=0.8
  * **minimum_consecutive_frames=10**
* No smoother
* No camera compensation
### Observations:
**MAJOR improvement in tracking consistency.**

## 9. Tracking: High Consecutive Frames and Matching
### Settings:
* Tracker: ByteTrack
  * track_activation_threshold = 0.25
  * lost_track_buffer = 30
  * **minimum_matching_threshold=0.9**
  * **minimum_consecutive_frames=10**
* No smoother
* No camera compensation
### Observations:
Good as well, PTZ reaction is slightly slower.

## 10. Smoother
### Settings: 
* Detector: RF-DETERBase
* Tracker: ByteTrack
  * track_activation_threshold = 0.25
  * lost_track_buffer = 30
  * minimum_matching_threshold=0.8,
  * minimum_consecutive_frames=1
* **Supervision smoother (default settings)**
* No camera compensation
### Observations:
Shows artifacts when camera moves fast (boxes no longer very aligned with the objects). Should try again after motion compensation.

## 11. Smoother with Optimal Track
### Settings: 
* Detector: RF-DETERBase
* Tracker: ByteTrack
  * track_activation_threshold = 0.25
  * lost_track_buffer = 30
  * minimum_matching_threshold=0.8,
  * **minimum_consecutive_frames=10**
* **Supervision smoother (default settings)**
* No camera compensation
### Observations:
Same as #10.
