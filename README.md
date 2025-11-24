📸 Face Detection Using OpenCV (Colab Camera Capture)

This project captures an image using Google Colab camera, then detects faces using OpenCV DNN (Deep Neural Network) based face detector.

⸻

🧾 Features
	•	Capture photo directly from laptop/phone camera
	•	Resize and preprocess the image
	•	Load OpenCV DNN face detection model
	•	Draw bounding box + confidence on detected faces

⸻

📁 Requirements

Install / import:


import cv2
import numpy as np
import imutils
from google.colab.patches import cv2_imshow

Download model files:
deploy.prototxt
res10_300x300_ssd_iter_140000.caffemodel

📷 How It Works
	1.	Opens your camera inside Google Colab
	2.	Takes a photo and saves it as photo.jpg
	3.	Loads the pre-trained Caffe model
	4.	Processes the image and detects faces
	5.	Draws red rectangles around detected faces

⸻

🧠 Model Used

OpenCV DNN Face Detector:
	•	Architecture: Single Shot Detector (SSD)
	•	Base Network: ResNet-10
	•	Framework: Caffe

⸻

▶️ Steps to Run
	1.	Run the code cell to capture image
	2.	Wait for the “Capture” button
	3.	Click to take photo
	4.	Model loads automatically
	5.	Output image with face box will be shown

⸻

📌 Code Structure
	•	take_photo() → Opens camera
	•	Load model → readNetFromCaffe()
	•	Preprocess image → blobFromImage()
	•	Detect faces → net.forward()
	•	Draw bounding box

⸻

🎯 Output Example
	•	Face highlighted with bounding box
	•	Confidence score above the box



