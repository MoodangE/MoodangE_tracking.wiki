# Localization & Congestion Degree for Gachon University echo bus

## Graduation

Our project introduce youtube

- [Graduation Project 1](https://youtu.be/Z9AtBayaxu8)
- [Graduation Project 2](https://youtu.be/66w46SFHL2k)
- [Graduation Project 3](https://youtu.be/TrjyWJWqiT8)

---

## Abstract

As part of school welfare, Gachon University has an eco-bus (hereinafter referred to as moodang) that travels around the campus. Compared to the limited number of moodang, there are many situations in which users occur. In this situation, the location of the moodang and the number of people waiting are unknown until you check the bus stop yourself. This document proposes a project in which a shaman tells you the location of a location. The camera is attached to the shaman to predict the location according to the surrounding objects, and the camera is installed at the stop to calculate the congestion level and provide information through the web page.

## Demo

### 1. Device installed on the moodang (Camera Type 1 Device)
- The moodang recognizes objects located in the path
- Prediction of location based on recognized objects
- Send predicted results to the server
    
### 2. Device installed at the stop (Camera Type 2 Device)
- Recognize people who are within camera recognition
- Identify the number of people by categorizing only those who are waiting
- Send congestion level and headcount to server
    
### 3. Web page
- Receiving the location and stop congestion of the shaman from the server
- Indication of the location of the moodang located in the upward (Jungmun → AI Hall) path and the congestion level of the main gate
- Indication of the location of the moodang located in the downstream (AI pipe → main gate) route and the congestion of the AI pipe stop
- Provides information on moodang and congestion criteria
- Example   
  <img align="left" width="200" alt="webpage1" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/66dcdbdf-ba4a-4875-a977-0f20df078866">
  <img align="left"  width="200" alt="webpage2" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/746ef642-be3f-4a24-885f-2fcde82e3991">
  <img align="left"  width="200" alt="webpage3" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/9ac8047e-ddfb-4b35-bc3d-9723bd5005ff">
