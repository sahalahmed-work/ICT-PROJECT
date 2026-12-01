# Parking Fee Calculator & Records Management System

A lightweight web-based Parking Fee Calculator and Records Manager built with **HTML/CSS/JavaScript**, **Python (Flask)**, and **Microsoft Access (`.accdb`)**. It calculates parking charges automatically based on vehicle type and duration, tracks live revenue/vehicle analytics, supports filtering and record deletion, prints customer receipts, and stores/retrieves records directly from an MS Access database.

---

## Features

* **Automatic Fee Calculation:** Real-time calculation of total parked hours and parking fee as you enter vehicle details.
  * **Car:** Rs. 100 / hour
  * **Bike:** Rs. 50 / hour
* **Ceiling Hour Billing:** Any partial hour is rounded up to the next full hour (`Math.ceil`).
* **Overnight Parking Support:** Automatically handles exit times that cross midnight into the next day.
* **Live Hisaab / Revenue Dashboard:** Displays summary cards and table totals for:
  * Total Kamayi / Revenue (Rs.)
  * Total Vehicles parked (with Car vs. Bike count)
  * Category-wise revenue breakdown (Car vs. Bike)
  * Total billed hours
* **Smart Filtering & Search:** Filter records and live hisaab by **Date**, **Vehicle Type** (`Car` / `Bike`), or search by **Vehicle Number** (e.g., `CCT-087`).
* **Print Parking Slip:** Generate and print a clean receipt for any saved parking entry.
* **Delete Records:** Remove incorrect or unwanted entries directly from the MS Access database.
* **MS Access Integration:** Saves, queries, and deletes entries via REST API endpoints using `pyodbc`.
* **12-Hour Time Display:** Automatically formats stored `24-hour` time strings into readable `AM/PM` format in the records table.

---

## Project Structure

```text
parking-system/
├── app.py                   # Flask backend, analytics aggregation, and MS Access queries
├── Parking_System.accdb     # Microsoft Access database file
├── README.md                # Project documentation
└── templates/
    └── Parking.html         # Frontend UI, live summary cards, filters, slip & table logic

