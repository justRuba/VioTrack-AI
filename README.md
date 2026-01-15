# VioTrack AI: Automated Traffic Violation Detection

VioTrack AI is a multi-stage computer vision pipeline designed to detect vehicles, identify license plates using OCR, and analyze driver safety (seatbelt compliance) from static images.



## Features
* **Vehicle Detection:** Uses YOLOv8 to identify cars, trucks, and buses.
* **License Plate Recognition:** A fine-tuned YOLO model locates the plate, and EasyOCR extracts the alphanumeric text.
* **Seatbelt Compliance:** A specialized detection model identifies whether drivers are wearing seatbelts.
* **Automated Reporting:** Generates a pandas DataFrame summary of all detected violations.

## Tech Stack
* **Python 3.12**
* **YOLOv8 (Ultralytics):** Object detection.
* **EasyOCR:** Optical Character Recognition.
* **OpenCV:** Image pre-processing.
* **Matplotlib & Pandas:** Data visualization and logging.

## How It Works
The system follows a modular pipeline:

get_car_crops: Identifies vehicles and crops them with padding.

get_plate_text: Locates the license plate and runs OCR.

analyze_seatbelt: Evaluates the driver for a "No-Seatbelt" class.

Output: A visual annotated image and a summary table.
