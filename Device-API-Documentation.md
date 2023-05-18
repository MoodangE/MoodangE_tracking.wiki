# tracking_location_cam.py

A file containing a location prediction algorithm. It is implemented to store the captured image and send the results from the algorithm to the server.

This function parses command-line arguments and returns the parsed options.

### YOLOv5 Parameters

- `--weights` (default: 'best.pt'): Path to the model file(s).
- `--source` (default: 'yolov5/data/images'): File, directory, URL, or glob to the source image(s) or video(s). Use '0' for webcam.
- `--data` (default: 'yolov5/customDataset/gachon_road.yaml'): (Optional) Path to the customDataset.yaml file.
- `--imgsz` (default: [640]): Inference size in pixels, specified as height and width.
- `--conf-thres` (default: 0.3): Confidence threshold for object detection.
- `--iou-thres` (default: 0.4): Intersection over Union (IoU) threshold for non-maximum suppression (NMS).
- `--max-det` (default: 1000): Maximum number of detections per image.
- `--device` (default: ''): CUDA device(s) to use for inference. Use 'cpu' for CPU.
- `--view-img` (default: False): Whether to show the results.
- `--save-txt` (default: False): Whether to save the results to *.txt files.
- `--save-crop` (default: False): Whether to save the cropped prediction boxes.
- `--nosave` (default: False): Whether to save images/videos.
- `--classes`: Filter the detections by class. Specify the class indices after '--classes'. Example: `--classes 0 2 3`.
- `--agnostic-nms` (default: False): Whether to use class-agnostic NMS.
- `--augment` (default: False): Whether to use augmented inference.
- `--visualize` (default: False): Whether to visualize features.
- `--update` (default: False): Whether to update all models.
- `--project` (default: 'inference_cam'): Project name for saving the results.
- `--name` (default: 'exp'): Name for saving the results.
- `--exist-ok` (default: False): Whether it is OK to use an existing project/name without incrementing.
- `--line-thickness` (default: 3): Thickness of the bounding box in pixels.
- `--dnn` (default: False): Whether to use OpenCV DNN for ONNX inference.

### SORT Parameters

The following parameters are specific to the SORT algorithm for object tracking:

- `--sort-max-age` (default: 5): Maximum number of frames to keep tracking an object even if it is occluded or not detected.
- `--sort-min-hits` (default: 2): Start tracking an object only after it has been detected a certain number of times.
- `--sort-iou-thresh` (default: 0.1): Intersection-over-Union (IoU) threshold between two frames for association.

### Location Prediction Parameters

The following parameters are specific to detecting description:

- `--start-point` (default: 'AI'): Category of the starting point. Available options: 'MainGate', 'Tunnel', 'Education', 'EduMainLib', 'Student', 'AI', 'MainLib', 'Rotary', 'Art'.
- `--sum-time` (default: 5.0): Designated time in seconds based on an image with FPS 30.
- `--bus-id` (default: 'moodang_1'): Bus number (moodang_1) or device MAC number.
- `--bus-power` (default: True): Indicates whether the bus is starting or not, in boolean form.


***

# tracking_location_db.py

A file containing a location prediction algorithm. The speed of computation has been improved by implementing to send only the results from the algorithm to the server without storing the captured images.

This function parses command-line arguments and returns the parsed options.

### YOLOv5 Parameters

- `--weights` (default: 'best.pt'): Path(s) to the model.
- `--source` (default: 'yolov5/data/images'): File, directory, URL, or glob for the input source. Use '0' for webcam.
- `--data` (default: 'yolov5/customDataset/gachon_road.yaml'): (Optional) Path to the custom dataset YAML file.
- `--imgsz`, `--img`, `--img-size` (default: [640]): Size of the input images for inference, specified as height and width.
- `--conf-thres` (default: 0.3): Confidence threshold for object detection.
- `--iou-thres` (default: 0.4): Intersection over Union (IoU) threshold for non-maximum suppression (NMS).
- `--max-det` (default: 1000): Maximum number of detections per image.
- `--device` (default: ''): Device for inference. Use 'cuda:0' for GPU or 'cpu' for CPU.
- `--classes`: Filter the detections by class. Specify the class indices after '--classes'. Example: `--classes 0 2 3`.
- `--agnostic-nms`: Use class-agnostic NMS.
- `--augment`: Use augmented inference.
- `--visualize`: Visualize features.
- `--dnn`: Use OpenCV DNN for ONNX inference.

### SORT Parameters

The following parameters are specific to the SORT algorithm for object tracking:

- `--sort-max-age` (default: 5): Maximum number of frames to keep tracking an object even if it is occluded or not detected.
- `--sort-min-hits` (default: 2): Start tracking an object only after it has been detected a certain number of times.
- `--sort-iou-thresh` (default: 0.1): Intersection-over-Union (IoU) threshold between two frames for association.

### Location Prediction Parameters

The following parameters are specific to detecting description:

- `--start-point` (default: 'AI'): Category of the starting point. Available options: 'MainGate', 'Tunnel', 'Education', 'EduMainLib', 'Student', 'AI', 'MainLib', 'Rotary', 'Art'.
- `--sum-time` (default: 5.0): Designated time in seconds based on an image with an FPS of 30.
- `--bus-id` (default: 'moodang_1'): Bus number ('moodang_1') or device MAC number.
- `--bus-power` (default: True): Indicates whether the bus is starting or not, in boolean form.

***


# tracking_person_cam.py

File containing congestion calculation algorithms. It is implemented to store the captured image and send the results from the algorithm to the server.

This function parses command-line arguments and returns the parsed options.

### YOLOv5 Parameters

- `--weights` (default: 'yolov5/yolov5s.pt'): Path(s) to the model.
- `--source` (default: 'yolov5/data/images'): File, directory, URL, or glob for the input source. Use '0' for webcam.
- `--data` (default: 'yolov5/data/coco128_person.yaml'): (Optional) Path to the customDataset YAML file.
- `--imgsz`, `--img`, `--img-size` (default: [640]): Size of the input images for inference, specified as height and width.
- `--conf-thres` (default: 0.3): Confidence threshold for object detection.
- `--iou-thres` (default: 0.2): Intersection over Union (IoU) threshold for non-maximum suppression (NMS).
- `--max-det` (default: 1000): Maximum number of detections per image.
- `--device` (default: ''): Device for inference. Use 'cuda:0' for GPU or 'cpu' for CPU.
- `--view-img`: Show results.
- `--save-txt`: Save results to *.txt files.
- `--save-crop`: Save cropped prediction boxes.
- `--nosave`: Do not save images/videos.
- `--classes`: Filter the detections by class. Specify the class indices after '--classes'. Example: `--classes 0 2 3`.
- `--agnostic-nms`: Use class-agnostic NMS.
- `--augment`: Use augmented inference.
- `--visualize`: Visualize features.
- `--update`: Update all models.
- `--project` (default: 'inference_person'): Save results to project/name.
- `--name` (default: 'exp'): Save results to project/name.
- `--exist-ok`: Existing project/name is OK, do not increment.
- `--line-thickness` (default: 3): Bounding box thickness in pixels.
- `--dnn`: Use OpenCV DNN for ONNX inference.

### SORT Parameters

The following parameters are specific to the SORT algorithm for object tracking:

- `--sort-max-age` (default: 5): Maximum number of frames to keep tracking an object even if it is occluded or not detected.
- `--sort-min-hits` (default: 2): Start tracking an object only after it has been detected a certain number of times.
- `--sort-iou-thresh` (default: 0.1): Intersection-over-Union (IoU) threshold between two frames for association.

### Congestion Calculate Parameters

The following parameters are specific to detecting description:

- `--sum-time` (default: 5.0): Designated time in seconds based on an image with an FPS of 30.
- `--filming-location` (default: 'MainGate'): Filming location for congestion level. Available options: 'MainGate', 'AI'.


***


# tracking_person_db.py

File containing congestion calculation algorithms. The speed of computation has been improved by implementing to send only the results from the algorithm to the server without storing the captured images.

This function parses command-line arguments and returns the parsed options.

### YOLOv5 Parameters

- `--weights` (default: 'yolov5/yolov5s.pt'): Path(s) to the model.
- `--source` (default: 'yolov5/data/images'): File, directory, URL, or glob for the input source. Use '0' for webcam.
- `--data` (default: 'yolov5/data/coco128_person.yaml'): (Optional) Path to the customDataset YAML file.
- `--imgsz`, `--img`, `--img-size` (default: [640]): Size of the input images for inference, specified as height and width.
- `--conf-thres` (default: 0.3): Confidence threshold for object detection.
- `--iou-thres` (default: 0.2): Intersection over Union (IoU) threshold for non-maximum suppression (NMS).
- `--max-det` (default: 1000): Maximum number of detections per image.
- `--device` (default: ''): Device for inference. Use 'cuda:0' for GPU or 'cpu' for CPU.
- `--classes`: Filter the detections by class. Specify the class indices after '--classes'. Example: `--classes 0 2 3`.
- `--agnostic-nms`: Use class-agnostic NMS.
- `--augment`: Use augmented inference.
- `--visualize`: Visualize features.
- `--dnn`: Use OpenCV DNN for ONNX inference.

### SORT Parameters

The following parameters are specific to the SORT algorithm for object tracking:

- `--sort-max-age` (default: 5): Maximum number of frames to keep tracking an object even if it is occluded or not detected.
- `--sort-min-hits` (default: 2): Start tracking an object only after it has been detected a certain number of times.
- `--sort-iou-thresh` (default: 0.1): Intersection-over-Union (IoU) threshold between two frames for association.

### Congestion Calculate Parameters

The following parameters are specific to detecting description:

- `--sum-time` (default: 5.0): Designated time in seconds based on an image with an FPS of 30.
- `--filming-location` (default: 'MainGate'): Filming location for congestion level. Available options: 'MainGate' or 'AI'.
