# Face Detection Project

This project uses **OpenCV** and your **mobile phone camera** (via the IP Webcam app) to detect and recognize faces.

## Features

* Capture images using your phone's camera over Wi-Fi
* Store images for training
* Recognize faces in real-time using a trained model

## Requirements

* Python 3.x
* IP Webcam (Android app)
* Dependencies listed in `requirements.txt`

## Installation

1. Clone this repository:

```bash
git clone https://github.com/yourusername/face-detection-project.git
cd face-detection-project
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

### 1. Setup IP Webcam

* Install **IP Webcam** app on your Android device.
* Open the app and scroll down to **Start Server**.
* Click **Start Server** to start streaming your camera.
* Note the **IP address** displayed (e.g., `http://192.168.1.5:8080`).

### 2. Collect Data

* Open `collect_data.py` in a text editor.
* In the URL section, paste your IP Webcam's IP address.
* Run:

```bash
python collect_data.py
```

* This will store captured images in the `images/` folder.

### 3. Recognize Faces

* Once you have collected enough images, run:

```bash
python recognize.py
```

* The script will use your camera feed to recognize faces.

## Files

* `collect_data.py` → Capture and store images from IP Webcam.
* `recognize.py` → Detect and recognize faces in real-time.
* `haarcascade_frontalface_default.xml` → Haar Cascade classifier.
* `final_model.h5` → Saved trained model.
* `images/` → Folder containing collected images.

## Notes

* Ensure your phone and computer are connected to the same Wi-Fi network.
* IP Webcam is available on the Google Play Store.
* For better accuracy, collect multiple images in different lighting conditions.
