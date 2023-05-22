Camera Type 1 Device

We implemented detection using [open source](https://github.com/ultralytics/yolov5) [1]. The open source can easily detect multiple objects. However, since only multiple object detection is possible, we had to use [open source](https://github.com/abewley/sort) [2]) that could be tracked. We combined these two open sources to make them traceable for multiple objects. Among the objects detected, there was a class that could only be recognized on campus, so we created and used the [Dataset](https://universe.roboflow.com/moodange-z2rth/gachon_univ_objects)[3]. Using the weights learned from this, we assigned class and id values to campus objects to record detected objects.

It records detected objects for a set time, predicts the location of the bus through recorded information, and sends the predicted information and bus id values to the server.

The sequence of implementations is described.

<img alt="yolov5_logo" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/9f51ce43-f909-4988-b6de-f4854b5ec9d6">

Object detection is based on YOLOv5, an open source.

1. Use YOLOv5 to obtain bounding boxes of detected objects.

    <img width="800" alt="detect1" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/3fc81b87-9d18-4214-8615-194d2223bad6">
    
    The corresponding picture may confirm that the model learned through custom data detects objects inside the school.
    
2. In order to be given an ID value as a pre-emptive condition, the object must be recognized several times, not only once.
3. Recognize that the bounding box of an object is the same object through the SORT algorithm and give an id value.

    <img width="800" alt="yolov5_logo" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/fccdfb40-14f0-4801-a2c1-c25fd6a1872f">
    
4. Classes with ID values are recorded for a certain period of time and the recording results are delivered to the location prediction algorithm.
5. The prediction algorithm derives location prediction using the type and frequency of the detected classes.
6. Send the derived results to the server along with bus information such as the ID value of the bus and route direction information of the bus.

    <img width="400" alt="server1" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/c4dc71d1-b48a-47c5-a1d6-3656554d72bf">

Considering the travel speed of the bus and the distance between the main sections of the bus, it was judged that **5 s** was the most appropriate for real-time update, and the location prediction was the best considering the actual short-distance movement.

## Camera Type 2 Device

We used a combination of [open source](https://github.com/ultralytics/yolov5) [1] and [open source](https://github.com/abewley/sort) [2] used by Camera Type 1 Device. Although human recognition datasets were needed to detect people, the creation of datasets by shooting on campus used [COCO dataset](https://ultralytics.com/assets/coco128.zip) [4], an open dataset provided by YOLOv5 due to privacy concerns. From this, we used the weights we learned to detect people and give them an id value to record the detected people.

You can see that the detected appearance is recognized as shown in the picture below.

<img width="800" alt="person_detect" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/f68b0a53-e7ae-4dc1-8b87-479f71b3f04f">

Record the ID values of the people who have been detected for a given time and identify the people who are waiting through the recorded information. The congestion level and number are sent to the server according to the congestion classification for the identified person.

It will be saved on the server as shown in the picture below.

<img width="400" alt="server2" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/c1915f86-5265-444d-9783-1617fb75db5e">

## Server

We used Google's Firebase Realtime Database. We judged that the size of the data received from the device is not large, and the real time reflected in real time is important. For this reason, we selected and used the Replime Database instead of the Firebase Database.

Camera Type 1 Device and Camera Type 2 Device use socket communication with the server to send and receive data.

## Web Page

<img align="left" width="200" alt="webpage1" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/66dcdbdf-ba4a-4875-a977-0f20df078866">
<img align="left" width="200" alt="webpage2" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/746ef642-be3f-4a24-885f-2fcde82e3991">
<img width="200" alt="webpage3" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/9ac8047e-ddfb-4b35-bc3d-9723bd5005ff">

> In order **page type 1**, **page type 2**, **page type 3**

Page types 1 and 2 are pages where you can check the route of buses on campus.

The web page can receive data from the server and check the location of the bus as shown in the picture above. 

At the bottom of the page, you can view congestion information about the congestion level of the station where you usually board.

Page Type 3 describes bus guidance and congestion criteria.

## Reference

[1] YOLOv5 : [https://github.com/ultralytics/yolov5](https://github.com/ultralytics/yolov5)

[2] SORT : [https://github.com/abewley/sort](https://github.com/abewley/sort)

[3] Gachon_univ_objects Project Dataset : [https://universe.roboflow.com/moodange-z2rth/gachon_univ_objects](https://universe.roboflow.com/moodange-z2rth/gachon_univ_objects)

[4] COCO128 Dataset : [https://ultralytics.com/assets/coco128.zip](https://ultralytics.com/assets/coco128.zip)
