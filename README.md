# HealthBridge

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Express](https://img.shields.io/badge/Express-222222?style=flat-square&logo=express&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

HealthBridge is a telemedicine prototype for rural communities. Doctors publish available time slots, patients find doctors by speciality and book a slot, and both can check their schedules in **My Appointments**.

[Flutter app](Front-End/lib/) · [Express API](Back-End/routes/) · [Local setup](#run-the-appointment-prototype-locally)

## How a booking works

```mermaid
sequenceDiagram
    participant D as Doctor
    participant A as Booking API
    participant P as Patient
    D->>A: Publish a date and time slots
    P->>A: Find a doctor by speciality
    A-->>P: Return available doctors
    P->>A: Request a doctor's available slots
    A-->>P: Return open slots
    P->>A: Book a slot
    A->>A: Save appointment and mark slot booked
    A-->>P: Confirm booking
    D->>A: View appointments
    A-->>D: Return updated schedule
```

The [booking route](Back-End/routes/bookAppointment.js) saves the appointment and marks the slot as booked in one MySQL transaction. Once the last slot is booked, the doctor no longer appears in [search results](Back-End/routes/appointment.js) until they publish new availability.

## Prototype screens

- [Symptom checker](Front-End/lib/screens/ai_symptom_checker.dart) displays the same example response for every input. It does not run a diagnostic model.
- [Teleconsultation](Front-End/lib/screens/teleconsultation.dart) previews the call interface without connecting a video stream.
- [Medication reminders](Front-End/lib/screens/medicine_reminder.dart) are stored in memory while the screen is open.

## Run the appointment prototype locally

Use Node.js 18 or newer with npm, MySQL, and [Flutter](https://docs.flutter.dev/install) with Dart 3. Run the app on an Android or iOS device, emulator or simulator. Use fictional patient data for the demo.

```bash
git clone https://github.com/Sathwik-Madhusudan/Health-Bridge.git
cd Health-Bridge
```

### 1. Prepare MySQL

The repository has no migration script. Create an empty local database named `healthbridge_demo`, select it in your MySQL client and run the example below. The five tables match the queries in the [API routes](Back-End/routes/).

<details>
<summary>Minimal MySQL schema for a local demo</summary>

```sql
CREATE TABLE users (
  user_id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(150) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  role VARCHAR(20) NOT NULL
);

CREATE TABLE patients (
  patient_id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL UNIQUE,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE TABLE doctors (
  doctor_id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL UNIQUE,
  specialization VARCHAR(100) NOT NULL,
  clock_in_status VARCHAR(20) NOT NULL DEFAULT 'inActive',
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE TABLE doctor_availability (
  availability_id INT AUTO_INCREMENT PRIMARY KEY,
  doctor_id INT NOT NULL,
  available_date DATE NOT NULL,
  time_slot VARCHAR(30) NOT NULL,
  is_booked BOOLEAN NOT NULL DEFAULT FALSE,
  FOREIGN KEY (doctor_id) REFERENCES doctors(doctor_id)
);

CREATE TABLE appointments (
  appointment_id INT AUTO_INCREMENT PRIMARY KEY,
  doctor_id INT NOT NULL,
  patient_id INT NOT NULL,
  availability_id INT NOT NULL UNIQUE,
  status VARCHAR(30) NOT NULL,
  FOREIGN KEY (doctor_id) REFERENCES doctors(doctor_id),
  FOREIGN KEY (patient_id) REFERENCES patients(patient_id),
  FOREIGN KEY (availability_id) REFERENCES doctor_availability(availability_id)
);
```

</details>

### 2. Start the API

Create `Back-End/.env` with the following names. Replace the sample values with your local database settings and a freshly generated signing secret.

```dotenv
DB_HOST=127.0.0.1
DB_NAME=healthbridge_demo
DB_USER=your_local_mysql_user
DB_PASSWORD=your_local_mysql_password
JWT_SECRET=replace_with_a_random_signing_secret
```

From the repository root:

```bash
cd Back-End
npm ci
node server.js
```

Wait for `Connected to MySQL database!`. The [server](Back-End/server.js) listens on port `5000`. On a fresh database, opening `http://127.0.0.1:5000/api/patient/doctors/ENT` should return `[]`.

### 3. Connect the Flutter app

In [the Flutter services](Front-End/lib/services/), replace the hard-coded server addresses with the address of your local API. For the standard Android emulator, use `http://10.0.2.2:5000`. Keep the path suffixes shown below.

| Service file | What to set |
|---|---|
| `authService.dart`, `appointmentService.dart` | Set `baseUrl` to the server address, without `/api`. |
| `myAppointmentService.dart` | Set `baseUrl` to the server address **with** `/api`. |
| `setAvailabilityService.dart` | Replace the server address in both URLs, keeping their `/api/...` paths. |

In a second terminal, from the repository root:

```bash
cd Front-End
flutter pub get
flutter run
```

### 4. Try one booking

Registration opens the dashboard, but only [logging in](Front-End/lib/services/authService.dart) sets the doctor or patient ID used for bookings.

1. Register a test doctor. Open **Profile → Logout**, then log in with the **Doctor** role.
2. Choose **Set Availability** and publish a time slot. The [registration route](Back-End/routes/auth.js) assigns a speciality at random. Check `SELECT doctor_id, specialization FROM doctors;` for the assigned value rather than relying on the dashboard’s sample text.
3. Log out and register a test patient. Open **Profile → Logout** again, then log in with the **Patient** role.
4. Choose **Book Appointment**, select the doctor’s speciality and book the open slot. Check **My Appointments** for the booking.
