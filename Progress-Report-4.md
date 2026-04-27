# Progress Report 4: ESP32-CAM Firmware (Arduino)

## i) Proof of Work

The ESP32-CAM was configured and programmed using the Arduino IDE to act as the primary video source for the system. Multiple versions of the firmware were developed and tested, including initial testing builds, iterative configurations, and a finalized production-ready version.

The firmware successfully initializes the camera, connects to the local Wi-Fi network, and exposes a live video stream endpoint. Testing confirmed that the stream could be accessed through a browser and consumed by the backend detection pipeline.

The project also includes documented testing notes from earlier firmware stages, capturing observed behavior and adjustments made during development.

<img width="915" height="612" alt="image" src="https://github.com/user-attachments/assets/d7b13a56-69e0-4b0e-9505-2f15226ef48f" />

<img width="940" height="481" alt="image" src="https://github.com/user-attachments/assets/8a5e9d3a-1642-436e-85a3-459878666453" />

<img width="804" height="683" alt="image" src="https://github.com/user-attachments/assets/c9ad7207-a439-462b-a1c2-6fe3410eb089" />
 
Browser accessing camera stream at http://<camera-ip>:81/stream

Different ESP32 Versions available in repo

<img width="394" height="183" alt="image" src="https://github.com/user-attachments/assets/8535701d-7b80-4876-8f97-8a32ce2c87d7" />

---

## ii) Relevance

The ESP32-CAM was part of the original system design and serves as the hardware foundation of the entire project. It is responsible for capturing and transmitting video data into the system.

Without a functioning camera source, the backend, detection pipeline, and storage components would not have any data to process, making this a critical piece of the overall architecture.

---

## iii) Explanation / Details / Documentation

The firmware was developed using the Arduino framework to control the ESP32-CAM module. It handles camera initialization, Wi-Fi connectivity, and the generation of a live MJPEG video stream.

Multiple iterations were created to refine performance, stability, and usability. These included adjustments to camera settings, connection handling, and stream behavior to ensure compatibility with the backend and detection pipeline.

The firmware outputs a continuous video stream that is consumed by the local backend, allowing the system to process frames for detection and recording. Configuration files were structured to avoid exposing sensitive information such as Wi-Fi credentials.

During testing, some limitations were observed, including settings resetting after reboot and stream conflicts when accessed by multiple consumers. These behaviors were documented and considered during integration with the rest of the system.