# Railway Track Intrusion Detection System

##  Overview
This project detects and tracks unauthorized persons trespassing on railway tracks using YOLOv5 and OpenCV. It helps railway authorities enhance safety by generating real-time alerts.

## Libraries Used
- **YOLOv5** → Object detection model to detect people in frames
- **OpenCV** → Video reading, frame processing, and drawing bounding boxes
- **NumPy** → Array operations
- **Torch** → Deep learning inference for YOLO
- **Base64 / IPython.display** → For displaying videos in Colab
- **smtplib / twilio** → (Optional) Email/SMS alerts

## How It Works
1. Load YOLOv5 pretrained weights (`yolov5s.pt`)
2. Read each frame of the video
3. Detect "person/animals" objects in the frame
4. Check if the person/animals is inside a **restricted railway track area**
5. Mark intrusion events and log them
6. Optionally send alerts to authorities

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt

2. Place your test videos inside the videos folder
3. Run the detection script: detection.py
