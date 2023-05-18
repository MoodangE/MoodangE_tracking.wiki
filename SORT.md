reference [https://arxiv.org/abs/1602.00763](https://arxiv.org/abs/1602.00763)

### Object Tracking with SORT
SORT (Simple Online and Realtime Tracking) is a widely used tracking algorithm in computer vision applications for tracking objects in videos or image sequences. It is an efficient and straightforward algorithm that combines object detection and data association.
SORT is recognized for its simplicity and real-time performance, making it suitable for tracking applications such as surveillance, autonomous driving, and activity recognition. It provides robust tracking even in the presence of occlusions, cluttered backgrounds, and varying object appearances.

### SORT Algorithm Sequence Step

1. **Detection**: Objects are detected in each frame using an object detection algorithm like YOLO, SSD, or Faster R-CNN. The detected objects are represented by bounding boxes.

2. **Data Association**: Data association aims to match detected objects across frames to maintain their identities. It utilizes motion information and appearance similarity. SORT employs the Kalman filter to predict the future location of each object based on its previous state and velocity. The Hungarian algorithm is then used to find the best matches between predicted and detected objects, considering their distance and appearance similarity.

3. **State Update**: Once associations are determined, the Kalman filter is employed to update the state of each object, including its position, velocity, and other relevant attributes. The Kalman filter handles occlusions and ensures smooth object tracks.

4. **Track Management**: SORT maintains a set of active tracks for the objects being tracked. It tracks each object's age, the number of consecutive detections, and the number of frames since the last detection. New objects are initialized as new tracks, while tracks that haven't been updated for a certain number of frames are considered inactive and removed.

