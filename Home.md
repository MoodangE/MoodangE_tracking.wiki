# MoodangE
‘**MoodangE**’ is a project to inform students of the location and congestion of Gachon University's eco-bus.

# Introduction

Gachon University has an eco-bus called 'Moodang'."Mudang" is a means of transportation in school that many students use.However, the convenience function (notification) is not configured compared to the user.We decided to conduct this project to identify the location of these convenience functions with only one monocular camera and to inform users of the location.

# Dataset

Forty-six images and images were divided into frames to generate images. The created image was directly labeled to create a dataset.

Data Source link : [https://app.roboflow.com/ds/980dF7KDLx?key=a7GrFzosPz](https://app.roboflow.com/ds/980dF7KDLx?key=a7GrFzosPz)



<details open>
<summary>Install</summary>

```bash
git clone https://github.com/MoodangE/MoodangE_tracking  # clone
cd MoodangE_tracking
pip install -r requirements.txt  # install
```

</details>

<br/>


<details open>
<summary>Inference with tracking.py</summary>

`tracking.py` runs inference on a variety of sources,
downloading [models](https://github.com/ultralytics/yolov5/tree/master/models) automatically from the latest
YOLOv5 [release](https://github.com/ultralytics/yolov5/releases) and saving results to `runs/detect`.

<br/>

**Command Format**
- Save Results as Image Using webcam

   ```bash
   python tracking_cam.py --source 0 # webcam
   ```

- Save Results as Image Using Video file

   ```bash
   python tracking_cam.py --source "path/vid.mp4" --view-img # video
   ```

- Command Format about save results as image using 'custom weights' 
   ```bash
   python tracking_cam.py --weights "path/custom_weight.pt" --data "path/custom_yaml.yaml" --source "path\vide.mp4" --view-img
   ```

<br/>

**Test Command (Detecting information)**
- Save Results (Detecting information) as Image Using '_custom weights_'
   ```bash
   python tracking_cam.py --weights best_1107.pt --data yolov5/customDataset/gachon_road.yaml --source 0 --view-img
   ```

- Save Result (Detecting information) as Text Using '_custom weights_'
   ```bash
   python tracking_location.py --weights best_1107.pt --data yolov5/customDataset/gachon_road.yaml --source 0 --view-img
   ```

<br/>

**Test Command (Prediction of Gachon University's Location)**

* When collecting information to track your location, it is recommended that you collect it for about 5 seconds.<br>
  Ex) FPS = 30, 

- Save Results (Prediction of Gachon University's Location) as Image Using '_custom weights_'
   ```bash
   python tracking_cam.py --weights best_1107.pt --data yolov5/customDataset/gachon_road.yaml --source 0 --view-img
   ```

- Save Result (Prediction of Gachon University's Location) as Text Using '_custom weights_'
   ```bash
   python tracking_location.py --weights best_1107.pt --data yolov5/customDataset/gachon_road.yaml --source 0 --view-img
   ```

</details>

<br/>

<details open>
<summary>Train</summary>

1. Change wandb run name in `yolov5/train.py`


2. Use this command to run training
   ```bash
   cd yolov5
   python train.py --img 1920 --batch 4 --epochs 100 --data customDataset/gachon_road.yaml --cfg models/yolov5s.yaml --weights weights/yolov5s.pt
   ```

</details>

<br/>

<details>
<summary>Implements Reference</summary>

+ [tensorturtle/classy-sort-yolov5](https://github.com/tensorturtle/classy-sort-yolov5) : See How to Configure Two
  Repositories
+ [ultralytics/YOLOv5]( https://github.com/ultralytics/yolov5) : With No Modifications
+ [abewley/SORT](https://github.com/abewley/sort) : With minor Modifications

</details>