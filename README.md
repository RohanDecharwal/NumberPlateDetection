# 🚗 Number Plate Detection System

## 📌 Overview

This project is a Computer Vision-based system designed to automatically detect and recognize vehicle number plates. It is developed as part of a course project and demonstrates real-world application of image processing and OCR techniques.

The system captures vehicle images, extracts number plate text using OCR, and stores the results in a database for monitoring and analysis.

---

## 🎯 Problem Statement

Manual vehicle identification is inefficient and prone to errors, especially in high-traffic or emergency scenarios. This project automates number plate detection to improve efficiency, accuracy, and response time in applications such as traffic monitoring and smart corridor systems.

---

## 🚑 Use Case (Green Corridor System)

This project can be extended to a **Green Corridor System**, where emergency vehicles (like ambulances) require smooth and uninterrupted passage. The system helps monitor and track vehicles violating corridor rules.

---

## ⚙️ Features

* 📷 Capture vehicle images using camera
* 📡 Support for ESP32 image upload
* 🔍 Extract number plate text using EasyOCR
* 🧠 Image preprocessing for improved accuracy
* 🗄️ Store detected records in MySQL database
* 🌐 Web interface to view records
* 🧹 Option to clear all records

---

## 🛠️ Tech Stack

* Python 🐍
* OpenCV 👁️
* EasyOCR 🔤
* Flask 🌐
* MySQL 🗄️
* HTML, CSS 🎨

---

## 📂 Project Structure

```bash
NumberPlateDetection/
│── app.py
│── requirements.txt
│── README.md
│── .gitignore
│
├── camera/
│   └── camera.py
│
├── database/
│   └── db.py
│
├── ocr/
│   └── plate_reader.py
│
├── static/
│   ├── css/style.css
│   └── images/captures/
│
├── templates/
│   ├── index.html
│   └── records.html
```

---

## 🚀 How to Run

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/NumberPlateDetection.git
cd NumberPlateDetection
```

---

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3️⃣ Setup Database

Create a MySQL database named:

```
green_corridor
```

Run this SQL query:

```sql
CREATE TABLE vehicle_records (
    id INT AUTO_INCREMENT PRIMARY KEY,
    plate_number VARCHAR(20),
    image_path TEXT,
    detected_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### 4️⃣ Run the Application

```bash
python app.py
```

---

### 5️⃣ Open in Browser

```
http://localhost:5000
```

---

## 📸 Output

* Detected number plate displayed on UI
* Vehicle image stored with timestamp
* Records saved in database

---

## ⚠️ Challenges Faced

* Low lighting conditions affecting OCR accuracy
* Blurry or angled number plates
* Noise in captured images
* OCR misinterpretation of characters

---

## 🔮 Future Improvements

* Add YOLO-based number plate detection
* Improve OCR accuracy with deep learning
* Real-time video stream detection
* Automatic traffic signal control integration

---

## 👨‍💻 Author

**Rohan Decharwal**
B.Tech CSE (AIML)
VIT Bhopal University

---
