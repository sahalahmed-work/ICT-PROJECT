# Parking Fee Calculator & Records Management System

A lightweight web-based Parking Fee Calculator and Records Manager built with **HTML/CSS/JavaScript**, **Python (Flask)**, and **Microsoft Access (`.accdb`)**. It calculates parking charges automatically based on vehicle type and duration, and stores/retrieves records directly from an MS Access database.

---

## Features

* **Automatic Fee Calculation:** Real-time calculation of total parked hours and parking fee as you enter vehicle details.
  * **Car:** Rs. 100 / hour
  * **Bike:** Rs. 50 / hour
* **Ceiling Hour Billing:** Any partial hour is rounded up to the next full hour (`Math.ceil`).
* **Overnight Parking Support:** Automatically handles exit times that cross midnight into the next day.
* **MS Access Integration:** Saves entries and fetches historical records via REST API endpoints using `pyodbc`.
* **12-Hour Time Display:** Automatically formats stored `24-hour` time strings into readable `AM/PM` format in the records table.

---

## Project Structure

```text
parking-system/
├── app.py                   # Flask backend and MS Access database operations
├── Parking_System.accdb     # Microsoft Access database file
├── README.md                # Project documentation
└── templates/
    └── Parking.html         # Frontend UI, styling, and fee calculation logic
