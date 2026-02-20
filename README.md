<p align="center">
  <img src="assets/banner.png" alt="Clinic Management System banner" width="100%" />
</p>

**Clinic Management System (CMS)**
A desktop Clinic Management System built with Tkinter and MySQL. It streamlines patient registration, prescription entry, and quick record lookup in a clean, full‑screen UI.

**Why This Was Built**
This project modernizes a paper-heavy clinic workflow by digitizing patient records and prescriptions. The goal is to reduce lookup time, improve data accuracy, and keep the experience fast and reliable on a local machine.

**Highlights**
- Secure login with password recovery prompt
- Fast patient lookup by ID from the home dashboard
- Patient registration with auto‑generated IDs
- Prescription management with export to `prescription_table.txt`
- Local MySQL storage for durable records

**Tech Stack**
- Python
- Tkinter (desktop UI)
- MySQL (data persistence)

**Screenshots**
<p align="center">
  <img src="assets/screenshots/login.png" alt="Login screen" width="48%" />
  <img src="assets/screenshots/home.png" alt="Home dashboard" width="48%" />
</p>
<p align="center">
  <img src="assets/screenshots/patient.png" alt="Patient registration" width="48%" />
  <img src="assets/screenshots/prescription.png" alt="Prescription entry" width="48%" />
</p>

**Setup**
1. Ensure Python 3 is installed and MySQL is running locally.
2. Install dependencies.

```bash
pip install mysql-connector-python
```

3. Create the database and tables used by the app.

```sql
CREATE DATABASE CMS;
USE CMS;

CREATE TABLE PatientRegistration (
  patient_id INT PRIMARY KEY,
  first_name VARCHAR(50),
  last_name VARCHAR(50),
  address VARCHAR(255),
  phone_number VARCHAR(20),
  gender VARCHAR(10),
  date_of_birth VARCHAR(20)
);

CREATE TABLE Prescription (
  prescription_id INT,
  patient_id INT,
  medication VARCHAR(100),
  dosage VARCHAR(50),
  frequency VARCHAR(50),
  duration VARCHAR(50)
);
```

4. Run the app.

```bash
python3 CMS.py
```

**Demo Credentials**
- Username: `admin`
- Password: `1234`
- Security question answer: `bruno`

**Usage Notes**
- The home screen search expects a valid `patient_id`.
- Exported prescriptions are written to `prescription_table.txt` in the project root.

**Success Criteria Coverage**
- Login and password recovery work reliably.
- New patients can be registered with unique IDs.
- Prescriptions can be added, stored, and exported.
- Patient records are searchable by ID.
- Records are retrieved quickly with reduced lookup time.
- Prescriptions link to registered patients by ID.
- Data entry flows are clear and efficient.

**Build (macOS)**
If you want a standalone macOS app bundle using `py2app`.

```bash
python3 setup.py py2app
```

**Project Info**
This is a legacy project rebuilt for portfolio presentation. The UI and workflow reflect a simple, focused clinic intake and prescription workflow.
