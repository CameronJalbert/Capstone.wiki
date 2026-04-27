# Progress Report 1: FastAPI + Uvicorn

## i) Proof of Work

The backend API was implemented using FastAPI and deployed locally using Uvicorn. The project includes the required dependencies, and the backend is started through a PowerShell script that launches the server using:

python -m uvicorn app.backend.main:app

The API successfully runs locally and exposes multiple endpoints used for system control, event handling, logging, and camera interaction. Runtime logs confirm repeated successful startup and operation of the backend service.

<img width="1767" height="378" alt="image" src="https://github.com/user-attachments/assets/66382ab3-ee42-44ea-846f-366854dd3b09" />

<img width="1684" height="169" alt="image" src="https://github.com/user-attachments/assets/a5f11db7-163f-4df2-984e-7f0437a9cfdd" />

<img width="715" height="110" alt="image" src="https://github.com/user-attachments/assets/98c4c523-d720-44c1-83bd-186e5a14914a" />

---

## ii) Relevance

The backend was part of the original system design and serves as the core control layer of the entire project. It connects all major components including the camera stream, detection pipeline, database, and dashboard.

Without this backend, the system would not be able to manage events, control processes, or provide a centralized interface for interaction.

---

## iii) Explanation / Details / Documentation

A full FastAPI backend was developed to handle all system operations. This includes API routes for health checks, event ingestion, storage management, logging, and system control. Uvicorn was used as the ASGI server to run the application locally on the Windows machine.

The backend acts as the central coordinator of the system. It receives data from the detection pipeline, stores event information, and exposes endpoints that allow the dashboard and other services to interact with the system.

Security was considered by implementing token-based protections for certain routes and keeping all services running locally instead of exposing them to the public internet. This aligns with the overall goal of maintaining a private and controlled environment.

While most backend functionality was successfully implemented, some endpoints—particularly related to camera control—showed instability during testing, indicating areas for future improvement.