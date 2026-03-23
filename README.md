# OrthoVision AI: Fracture Analysis System

## Overview
OrthoVision AI is a computer vision-based application designed to detect bone fractures from X-ray images using the YOLOv8 object detection model. The system provides visual outputs highlighting fracture regions along with heatmap-based visualization for better interpretability.

## Features
- Bone fracture detection using YOLOv8  
- RESTful API built with FastAPI  
- Image upload and real-time inference  
- Bounding box visualization for detected fractures  
- Grad-CAM–inspired heatmap visualization  

## Tech Stack
- Python  
- FastAPI  
- YOLOv8 (Ultralytics)  
- OpenCV  
- NumPy  
- HTML, CSS, JavaScript  

## How It Works
1. Upload an X-ray image  
2. The backend processes the image using YOLOv8  
3. Fracture regions are detected and highlighted  
4. Heatmap visualization is generated  
5. Results are returned via API  

## Project Structure

```
OrthoVision-AI/
│── app.py
│── requirements.txt
│── uploads/
│── results/
│── static/
│── README.md
```

## Setup Instructions
```bash
git clone https://github.com/tanvi-kelzarkar/OrthoVision-AI.git
cd OrthoVision-AI
pip install -r requirements.txt
uvicorn app:app --reload
