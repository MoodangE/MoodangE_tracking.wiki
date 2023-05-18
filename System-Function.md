Camera Type 1 Device

We implemented detection using [open source](https://github.com/ultralytics/yolov5) [1]. The open source can easily detect multiple objects. However, since only multiple object detection is possible, we had to use [open source](https://github.com/abewley/sort) [2]) that could be tracked. We combined these two open sources to make them traceable for multiple objects. Among the objects detected, there was a class that could only be recognized on campus, so we created and used the [Dataset](https://universe.roboflow.com/moodange-z2rth/gachon_univ_objects)[3]. Using the weights learned from this, we assigned class and id values to campus objects to record detected objects.

It records detected objects for a set time, predicts the location of the bus through recorded information, and sends the predicted information and bus id values to the server.

The sequence of implementations is described.

<img alt="yolov5_logo" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/9f51ce43-f909-4988-b6de-f4854b5ec9d6">

물체 탐지는 오픈 소소인 YOLOv5를 기반으로 합니다.

1. YOLOv5를 사용하여 탐지되는 물체의 bounding box를 얻습니다.

    <img width="800" alt="detect1" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/3fc81b87-9d18-4214-8615-194d2223bad6">
    
    해당 사진은 커스텀 데이터를 통해 학습된 모델이 학교 내부에 있는 물체들을 탐지하는 것을 확인 할 수 있다.
    
2. 선제 조건으로 ID 값이 부여받기 위해서는 물체가 한번만 탐지되지 않고 여러번 인식이 되어야합니다.
3. 물체의 bounding box를 SORT 알고리즘을 통해 같은 물체임을 인지하고 id값을 부여합니다.

    <img width="800" alt="yolov5_logo" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/fccdfb40-14f0-4801-a2c1-c25fd6a1872f">
    
4. ID 값이 부여진 클래스들은 일정시간 동안 기록하고, 기록 결과를 위치 예측 알고리즘으로 전달합니다.
5. 예측 알고리즘은 탐지한 클래스들의 종류와 빈도 등을 이용하여 위치 예측을 도출합니다.
6. 도출한 결과를 버스의 id값과 같은 버스 정보와 버스의 노선 방향 정보와 함께 서버로 보냅니다.
    
    <img width="400" alt="server1" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/c4dc71d1-b48a-47c5-a1d6-3656554d72bf">

버스의 이동속도와 버스 주요 구간 사이 거리를 고려하여 실시간 업데이트를 위해서는 기록 시간과 전송주기는 **5초**가 가장 적절하다고 판단하였고, 실제 짧은 구간의 이동을 고려하였을 때 가장 위치 예측이 좋았습니다.

## Camera Type 2 Device

우리는 Camera Type 1 Device에서 사용한 [오픈 소스](https://github.com/ultralytics/yolov5)[1]와 [오픈소스](https://github.com/abewley/sort)[2]를 결합하여 사용했습니다. 사람을 탐지하기 위해 사람 인식을 위한 데이터셋이 필요하였으나, 캠퍼스 내에서 촬영을 통한 데이터셋 제작은 개인정보 문제로 인하여 YOLOv5에서 제공하는 오픈 데이터셋인 [COCO 데이터셋](https://ultralytics.com/assets/coco128.zip)[4]을 사용했습니다. 이를 통해 학습한 가중치를 이용해 사람을 탐지하고 id값을 부여하여 탐지된 사람을 기록하도록 만들었습니다.

탐지되는 모습은 아래 사진과 같이 인식되는 것을 확인 할 수 있습니다.

<img width="800" alt="person_detect" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/f68b0a53-e7ae-4dc1-8b87-479f71b3f04f">

정해진 시간 동안 탐지한 사람들의 ID값을 기록하고, 기록된 정보를 통해 기다리는 사람을 파악합니다. 파악한 사람에 대하여 혼잡도 분류에 따라 혼잡도 레벨과 수를 서버로 전송합니다.

아래 사진과 같이 서버에 저장이 됩니다.

<img width="400" alt="server2" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/c1915f86-5265-444d-9783-1617fb75db5e">

## Server

우리는 Google의 Firebase Realtime Database를 이용했습니다. 디바이스로 부터 받는 데이터의 크기가 크지 않고, 실시간으로 반영되는 real time이 중요하다고 판단하였습니다. 이러한 이유로 Firabase의 Firebase Database가 아닌 Reatlime Database을 선정하여 사용하였습니다.

Camera Type 1 Device와 Camera Type 2 Device는 서버와 소켓 통신을 이용하여 데이터를 송수신 받습니다.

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
