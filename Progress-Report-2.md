# Progress Report 2: OpenCV + YOLO (Ultralytics)

## i) Proof of Work

The detection pipeline was implemented using OpenCV and the Ultralytics YOLO model. A Python script handles real-time frame processing, object detection, and event triggering. The system was executed through a Windows PowerShell script that continuously runs the detection loop.

Detection logs confirm that the system successfully identified objects (such as people) and generated events. These events resulted in saved snapshots and recorded video clips, showing that the full pipeline from detection to media output is functioning.

<img width="1947" height="523" alt="image" src="https://github.com/user-attachments/assets/5b000588-1904-4dfa-a480-f3acdad287e5" />

<img width="961" height="47" alt="image" src="https://github.com/user-attachments/assets/a12527c3-76da-47ed-a722-6b4c0eb67ce1" />

<img width="404" height="210" alt="image" src="https://github.com/user-attachments/assets/a40aeb1a-8488-4037-9d01-8ed12dcfbd70" /> 


<img width="198" height="169" alt="image" src="https://github.com/user-attachments/assets/ba157808-b9a8-403b-8492-9012eb879c77" />

---

## ii) Relevance

Object detection was a core part of the original system design. Instead of just streaming or recording video, the system needed to actively identify meaningful activity, such as a person at the door.

This component transforms the camera from a passive recording device into an intelligent system that can trigger events, capture important moments, and support future alerting features.

---

## iii) Explanation / Details / Documentation

The detection pipeline was built using OpenCV for frame handling and Ultralytics YOLO for object detection. The system processes frames from the live camera stream and runs inference to detect specific objects, primarily focusing on people.

To improve performance, motion-based filtering was introduced to reduce unnecessary processing. This ensures that the model only runs when activity is detected, helping maintain efficiency on local hardware.

When a detection occurs, the system generates an event, captures a snapshot, and records a short video clip. These outputs are stored locally and linked to the event system, allowing them to be accessed later through the backend.

All processing is done locally, which aligns with the project's goal of maintaining privacy and avoiding cloud-based analysis. While the detection pipeline worked effectively, there were occasional interruptions when the camera stream became unavailable, which required retries and highlighted areas for improved stream stability.