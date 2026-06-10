# 🛡️ SheDefend - Women's Safety & Emergency Alert System

## Overview

SheDefend is a Women’s Safety and Emergency Response System developed using FastAPI, JavaScript, HTML, CSS, SQLite, and Geolocation Services. The application enables women to instantly send emergency alerts to nearby police stations along with their real-time location and optional voice recordings during emergencies.

The system aims to provide rapid communication between victims and law enforcement authorities, improving emergency response efficiency and enhancing personal safety.

---

## Problem Statement

Women often face unsafe situations where immediate assistance is required. Traditional emergency reporting methods may consume valuable time and delay rescue operations.

SheDefend provides a one-click emergency alert mechanism that automatically identifies the nearest police station, shares live location details, and notifies authorities for faster intervention.

---

## Objectives

* Enhance women's safety through technology.
* Enable instant emergency alert generation.
* Share live location with nearest police stations.
* Provide real-time police alert management.
* Record and transmit voice evidence during emergencies.
* Improve emergency response efficiency.

---

## Key Features

### User Registration

* User profile registration
* State and region selection
* Contact information management

### Emergency Assistance

* One-click Panic Button
* Instant emergency alert generation
* Automatic police notification
* Real-time location sharing

### Geolocation Services

* GPS-based location tracking
* Interactive maps using Leaflet
* Route visualization
* Distance calculation to nearest police station

### Voice Recording

* Audio evidence recording
* Audio upload support
* Emergency voice message transmission

### Police Dashboard

* Secure police login
* View active emergency alerts
* Track victim information
* Mark victims as safe after rescue

### Database Management

* Alert storage
* Police station records
* User information management
* Emergency history tracking

---

## Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript
* Leaflet Maps API

### Backend

* Python
* FastAPI
* Uvicorn

### Database

* SQLite
* SQLAlchemy ORM

### Additional Technologies

* Geolocation API
* Audio Recording API
* REST APIs

---

## Project Architecture

```text
SheDefend/
│
├── index.html
├── styles.css
├── script.js
├── main.py
├── database.py
├── models.py
├── database.db
├── audio_records/
└── README.md
```

---

## System Workflow

1. User registers in the application.
2. User enters state and region information.
3. In an emergency, the user presses the PANIC button.
4. Current GPS location is captured.
5. Nearest police station is identified.
6. Emergency alert is generated.
7. Alert is sent to the police dashboard.
8. Police receive victim information and location.
9. Rescue operation is initiated.
10. Police mark the victim as safe after assistance.

---

## Modules

### User Module

* Registration
* Location Management
* Voice Recording

### Emergency Module

* Panic Alert System
* Location Tracking
* Alert Generation

### Police Module

* Police Login
* Alert Monitoring
* Rescue Status Management

### Database Module

* Data Storage
* Alert Records
* Police Station Information

---

## How to Run

### Install Dependencies

```bash
pip install fastapi uvicorn sqlalchemy python-multipart
```

### Start Backend Server

```bash
python main.py
```

Backend runs at:

```text
http://127.0.0.1:8000
```

### Launch Frontend

Open:

```text
index.html
```

in your browser.

---

## Applications

* Women's Safety Monitoring
* Emergency Response Systems
* Smart City Safety Solutions
* Community Protection Systems
* Public Safety Applications

---

## Future Enhancements

* Mobile Application (Android/iOS)
* AI-based Threat Detection
* SOS SMS Integration
* WhatsApp Emergency Alerts
* Live Video Streaming
* Facial Recognition Support
* Multi-Language Support
* Cloud Deployment

---

## Results

* Faster emergency reporting
* Real-time location sharing
* Improved police response
* Enhanced user safety
* Centralized alert monitoring

---

## Author

**THANMAI SIRI SANDU**

B.Tech Advanced Computer Science and Engineering

Vignan University

---

## License

This project is developed for educational, research, and academic purposes.
