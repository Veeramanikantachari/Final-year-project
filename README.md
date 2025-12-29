 Image Caption Generator
📌 Project Overview
This project implements an Image Caption Generation System using LSTM and CNN models. The application allows users to upload an image, and the trained deep learning model predicts a descriptive caption for it.
The system is built with Python, Flask, TensorFlow, Keras, PyTorch, and OpenCV, and integrates a simple user interface for signup, login, and caption generation.

⚙️ Features
- New User Signup: Register with username, password, contact, email, and address.
- User Login: Secure login for registered users.
- Image Caption Generation: Upload an image → model predicts caption → caption displayed both as text and overlaid on the image.

🛠️ Installation Guide
1. Install Python 3.7.0
- During installation, check “Add to PATH”.
2. Install dependencies
- Run the following in Command Prompt:
      pip install -r requirements.txt
3. Install NLTK packages
- Run download_nltk.bat → click Download → wait until window turns green → close.
4. Start the server
- Double-click run.bat to launch the Django/Flask server.
- Open browser at: http://127.0.0.1:5000/index

📦 Requirements
Key dependencies (see requirements.txt for full list):
- numpy, pandas, PyMySQL
- nltk, Flask, Werkzeug
- opencv-python, opencv-contrib-python
- matplotlib, keras, tensorflow, h5py
- pycocotools-windows, Pillow
- torch, torchvision

🚀 Usage
- Start the server (run.bat).
- Go to http://127.0.0.1:5000/index.
- Sign up → log in → upload an image.
- The system generates and displays the caption.

🎯 Purpose
This project demonstrates how deep learning models (CNN + LSTM) can be applied to computer vision tasks, specifically generating natural language captions for images





