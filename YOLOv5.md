reference [https://docs.ultralytics.com/yolov5/](https://docs.ultralytics.com/yolov5/)

## YOLO: Real-Time Object Detection

YOLOv5 is a state-of-the-art real-time object detection algorithm. The term YOLO stands for "You Only Look Once," which refers to the algorithm's ability to detect objects in an image in a single forward pass through a neural network. YOLOv5 is an improved version of its predecessors (YOLOv1, YOLOv2, YOLOv3) and offers better accuracy and speed.

### Key Features

- **Real-time Object Detection**: YOLOv5 is designed for real-time object detection tasks, allowing it to process images or video streams in near real-time, making it suitable for applications that require fast inference speeds.

- **Single-stage Detector**: YOLOv5 is a single-stage object detector, meaning it directly predicts bounding boxes and class probabilities without using region proposal networks (RPNs) or anchor boxes. This design contributes to its efficiency and speed.

- **Versatility**: YOLOv5 is a versatile algorithm that can detect objects across a wide range of classes. It can be trained on custom datasets to detect specific objects of interest.

- **Different Model Sizes**: YOLOv5 comes in different model sizes, such as yolov5s, yolov5m, yolov5l, and yolov5x, with increasing complexity and accuracy. Users can choose the model size that best suits their requirements in terms of accuracy and inference speed.

- **Easy-to-Use**: YOLOv5 provides a user-friendly interface and offers pre-trained models, making it accessible to both researchers and developers who want to perform object detection tasks without extensive model design and training.

## Comparison to Other Detectors

For comparison, they trained YOLOv5-cls classification models on ImageNet for 90 years using 4xA100 instances, and trained ResNet and EfficientNet models with the same basic training settings to compare. All models were exported to ONNX FP32 and exported to tensor for CPU speed testing RTP16 for GPU speed testing. They ran all speed tests on Google Colab Pro for easy reproducibility.

| Model                                                                                              | size<br><sup>(pixels) | acc<br><sup>top1 | acc<br><sup>top5 | Training<br><sup>90 epochs<br>4xA100 (hours) | Speed<br><sup>ONNX CPU<br>(ms) | Speed<br><sup>TensorRT V100<br>(ms) | params<br><sup>(M) | FLOPs<br><sup>@224 (B) |
|----------------------------------------------------------------------------------------------------|-----------------------|------------------|------------------|----------------------------------------------|--------------------------------|-------------------------------------|--------------------|------------------------|
| [YOLOv5n-cls](https://github.com/ultralytics/yolov5/releases/download/v6.2/yolov5n-cls.pt)         | 224                   | 64.6             | 85.4             | 7:59                                         | **3.3**                        | **0.5**                             | **2.5**            | **0.5**                |
| [YOLOv5s-cls](https://github.com/ultralytics/yolov5/releases/download/v6.2/yolov5s-cls.pt)         | 224                   | 71.5             | 90.2             | 8:09                                         | 6.6                            | 0.6                                 | 5.4                | 1.4                    |
| [YOLOv5m-cls](https://github.com/ultralytics/yolov5/releases/download/v6.2/yolov5m-cls.pt)         | 224                   | 75.9             | 92.9             | 10:06                                        | 15.5                           | 0.9                                 | 12.9               | 3.9                    |
| [YOLOv5l-cls](https://github.com/ultralytics/yolov5/releases/download/v6.2/yolov5l-cls.pt)         | 224                   | 78.0             | 94.0             | 11:56                                        | 26.9                           | 1.4                                 | 26.5               | 8.5                    |
| [YOLOv5x-cls](https://github.com/ultralytics/yolov5/releases/download/v6.2/yolov5x-cls.pt)         | 224                   | **79.0**         | **94.4**         | 15:04                                        | 54.3                           | 1.8                                 | 48.1               | 15.9                   |
|                                                                                                    |
| [ResNet18](https://github.com/ultralytics/yolov5/releases/download/v6.2/resnet18.pt)               | 224                   | 70.3             | 89.5             | **6:47**                                     | 11.2                           | 0.5                                 | 11.7               | 3.7                    |
| [ResNet34](https://github.com/ultralytics/yolov5/releases/download/v6.2/resnet34.pt)               | 224                   | 73.9             | 91.8             | 8:33                                         | 20.6                           | 0.9                                 | 21.8               | 7.4                    |
| [ResNet50](https://github.com/ultralytics/yolov5/releases/download/v6.2/resnet50.pt)               | 224                   | 76.8             | 93.4             | 11:10                                        | 23.4                           | 1.0                                 | 25.6               | 8.5                    |
| [ResNet101](https://github.com/ultralytics/yolov5/releases/download/v6.2/resnet101.pt)             | 224                   | 78.5             | 94.3             | 17:10                                        | 42.1                           | 1.9                                 | 44.5               | 15.9                   |
|                                                                                                    |
| [EfficientNet_b0](https://github.com/ultralytics/yolov5/releases/download/v6.2/efficientnet_b0.pt) | 224                   | 75.1             | 92.4             | 13:03                                        | 12.5                           | 1.3                                 | 5.3                | 1.0                    |
| [EfficientNet_b1](https://github.com/ultralytics/yolov5/releases/download/v6.2/efficientnet_b1.pt) | 224                   | 76.4             | 93.2             | 17:04                                        | 14.9                           | 1.6                                 | 7.8                | 1.5                    |
| [EfficientNet_b2](https://github.com/ultralytics/yolov5/releases/download/v6.2/efficientnet_b2.pt) | 224                   | 76.6             | 93.4             | 17:10                                        | 15.9                           | 1.6                                 | 9.1                | 1.7                    |
| [EfficientNet_b3](https://github.com/ultralytics/yolov5/releases/download/v6.2/efficientnet_b3.pt) | 224                   | 77.7             | 94.0             | 19:19                                        | 18.9                           | 1.9                                 | 12.2               | 2.4                    |

## How It Works

YOLOv5 operates based on a single-shot object detection approach. It follows these main steps:

1. **Input Preparation**: YOLOv5 takes an input image or a batch of images and resizes them to a fixed input size. The input images are then normalized and prepared for the neural network.

2. **Neural Network Architecture**: YOLOv5 employs a convolutional neural network (CNN) as its backbone architecture. The network consists of multiple convolutional layers that extract features from the input images at different scales and levels of abstraction.

3. **Feature Extraction**: The input images are processed through the CNN layers, and feature maps are generated. These feature maps capture the visual information and semantic representations of the objects present in the images.

4. **Anchor Boxes**: YOLOv5 utilizes anchor boxes, which are predefined bounding boxes of various sizes and aspect ratios. These anchor boxes act as references for predicting object locations and sizes.

5. **Prediction**: YOLOv5 predicts bounding boxes and class probabilities for objects by applying a series of convolutional and fully connected layers to the extracted feature maps. The network predicts the coordinates of bounding boxes, the corresponding class labels, and confidence scores for each prediction.

6. **Non-Maximum Suppression (NMS)**: To eliminate redundant and overlapping detections, YOLOv5 employs NMS. NMS compares the confidence scores of predicted bounding boxes and suppresses the boxes with lower scores if they significantly overlap with boxes having higher scores.

7. **Output**: The final output of YOLOv5 is a list of bounding boxes, along with the associated class labels and confidence scores. These predictions represent the detected objects in the input image.

8. **Post-processing**: After obtaining the output predictions, additional post-processing steps can be performed, such as filtering out detections below a certain confidence threshold or applying class-specific post-processing rules.

9. **Visualization or Utilization**: The output bounding boxes can be visualized on the input image, showing the detected objects and their class labels. Alternatively, the detection results can be used for further analysis, tracking, or integration into other applications.

Overall, YOLOv5's architecture allows it to efficiently and accurately detect objects in real-time, making it well-suited for various computer vision applications.

## YOLOv5 Architecture

![image](https://github.com/MoodangE/MoodangE_tracking/assets/71388566/b42b0eb3-9fcc-4d5a-9403-66e69ec25bbd)

YOLOv5 adopts a modified version of the YOLO (You Only Look Once) object detection architecture. The architecture can be summarized as follows:

1. **Backbone**: YOLOv5 uses a deep convolutional neural network as its backbone. The backbone network is responsible for extracting features from the input image and capturing the hierarchical representation of objects at different scales. The default backbone architecture in YOLOv5 is based on the CSPDarknet53 model.

2. **Neck**: YOLOv5 incorporates a neck module, which further processes the features obtained from the backbone. The neck module enhances the feature representation by incorporating contextual information and capturing multi-scale features. The PANet (Path Aggregation Network) is used as the neck module in YOLOv5.

3. **Head**: The head of YOLOv5 performs the final prediction. It consists of several convolutional layers followed by a global average pooling layer and fully connected layers. The head predicts bounding box coordinates, object class probabilities, and confidence scores for each prediction. YOLOv5 utilizes anchor boxes at multiple scales and aspect ratios to facilitate accurate object localization and classification.

4. **Training**: YOLOv5 employs an optimization algorithm, such as stochastic gradient descent (SGD), to train the network. The model is trained on a large labeled dataset, typically using the ground truth bounding box annotations and class labels. The training process involves minimizing a loss function that encompasses both localization and classification losses.

5. **Inference**: During inference, YOLOv5 takes an input image and passes it through the trained network. The network outputs a set of bounding box predictions, class labels, and confidence scores for the detected objects in the image.
