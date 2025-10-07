# **Data Collection Desktop App Wiki**

## **Home**

Welcome to the **Data Collection Desktop App Wiki**!

This project is a **secure, modular system for managing student records**, consisting of:

* **Desktop App** — primary interface for data entry
* **Mobile App** — student companion app for sensitive data entry and pairing
* **Backend API** — central server built with Dart + Shelf

This wiki contains documentation for **setup, architecture, workflow, and development guidelines**.

---

## **Table of Contents**

1. [[Project Overview](https://chatgpt.com/c/68de39bc-0c00-8323-999c-0634f28841f5#project-overview)](#project-overview)
2. [[System Architecture](https://chatgpt.com/c/68de39bc-0c00-8323-999c-0634f28841f5#system-architecture)](#system-architecture)
3. [[Setup Instructions](https://chatgpt.com/c/68de39bc-0c00-8323-999c-0634f28841f5#setup-instructions)](#setup-instructions)
4. [[Desktop App](https://chatgpt.com/c/68de39bc-0c00-8323-999c-0634f28841f5#desktop-app)](#desktop-app)
5. [[Mobile App](https://chatgpt.com/c/68de39bc-0c00-8323-999c-0634f28841f5#mobile-app)](#mobile-app)
6. [[Backend API](https://chatgpt.com/c/68de39bc-0c00-8323-999c-0634f28841f5#backend-api)](#backend-api)
7. [[Workflow](https://chatgpt.com/c/68de39bc-0c00-8323-999c-0634f28841f5#workflow)](#workflow)
8. [[Development Guidelines](https://chatgpt.com/c/68de39bc-0c00-8323-999c-0634f28841f5#development-guidelines)](#development-guidelines)
9. [[License](https://chatgpt.com/c/68de39bc-0c00-8323-999c-0634f28841f5#license)](#license)

---

## **Project Overview**

The desktop app is a **secure registration and data collection tool** designed to allow institutions to capture student records while respecting privacy.

**Key Features:**

* Student record creation and management
* QR-based pairing with mobile devices
* Integration with backend for syncing data
* Clear separation of sensitive data handled by students themselves

---

## **System Architecture**

```
Desktop App  ⇄  Backend (Dart/Shelf)  ⇄  Mobile App (Android/Java)
      │                                     ▲
      └─── QR Code for pairing ─────────────┘
```

**Flow:**

* Desktop app creates a student record → backend generates pairing token → QR code generated
* Mobile app scans QR → backend validates → student provides sensitive info
* Desktop app finalizes record → backend archives and clears pairing

---

## **Setup Instructions**

### **Desktop App**

1. Clone the repository:

```bash
git clone https://github.com/miracletim/ERegister.git
cd ERegister
```

2. Configure Gradle with JavaFX dependencies (see README).
3. Run the project:

```bash
./gradlew run
```

### **Backend**

* Dart + Shelf
* SQLite or PostgreSQL
* Endpoints: `/pair`, `/create_student`, `/fetch_record`

### **Mobile App**

* Android + Java (Retrofit for API calls)
* Activities: QR Scanner, Student Profile

---

## **Desktop App**

* **Packages:** `ui`, `services`, `models`, `utils`
* **Database:** SQLite for temporary record storage
* **Endpoints:** Connects to backend for pairing, student creation, and record fetch
* **UI:** JavaFX (or Swing) for registration workflow

---

## **Mobile App**

* **Activities:**

  * `MainActivity` → Scan QR, View Profile
  * `QRScanActivity` → Scans QR, communicates with backend
  * `StudentProfileActivity` → Displays HTML-based student record

* **Workflow:** Mobile app handles sensitive data entry and pairing session

---

## **Backend API**

* Built with Dart + Shelf

* **Endpoints:**

  * `/pair` → Handles mobile pairing requests
  * `/create_student` → Creates new student record
  * `/fetch_record` → Returns student record HTML for mobile or desktop

* **Database:** SQLite (local) or PostgreSQL (deployment)

* **Logic:** Pairing tokens, session management, record finalization

---

## **Workflow**

1. Desktop app initiates a new student record → backend generates pairing token
2. QR code generated and scanned by mobile app → backend validates pairing
3. Student enters sensitive info → backend updates record
4. Desktop app finalizes registration → backend archives and clears pairing
5. Updates or edits require new pairing session

---

## **Development Guidelines**

* Use Gradle to manage dependencies (JavaFX, JSON parsing, HTTP client)
* Write modular code (`ui`, `services`, `models`, `utils`)
* Handle backend responses and status codes properly
* Add unit and integration tests for services and API clients

---

## **License**

This project is licensed under **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)**.

* Share with attribution
* Non-commercial use only
* No modifications allowed

[[Full License](https://creativecommons.org/licenses/by-nc-nd/4.0/)](https://creativecommons.org/licenses/by-nc-nd/4.0/)
]