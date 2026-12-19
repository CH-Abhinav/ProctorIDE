# 🛡️ Proctor IDE: An IDE for Secure Exams

> A native Windows desktop assessment environment that moves exam security from the browser tab to the operating system.

Proctor IDE was developed as a Real-time/Field-Based Research Project at **Jawaharlal Nehru Technological University Hyderabad (University College of Engineering, Science & Technology)**, Department of Computer Science and Engineering, academic year 2025–2026.

---

## 📖 Overview

Browser-based proctoring platforms are limited by the browser sandbox: they cannot see or control the host operating system. A student can still run a VM, open a second browser, or use a desktop AI assistant, and the platform has no way to detect it. Most of them also cannot handle full-stack exams that need a local web server.

**Proctor IDE** takes a different approach. It is a native desktop kiosk that:

- **Locks down the OS** (suspends Windows Explorer, disables Task Manager)
- **Monitors the student with offline AI** (MediaPipe face detection on a background daemon thread)
- **Runs real projects** (integrated editor, terminal and embedded browser, including Django and local web servers)
- **Trusts nothing from the client** (a Django REST API is the single source of truth for sessions and submissions)

---

## ✨ Features

### 🖥️ Student Kiosk (Desktop Client)
- **Three-factor authentication** using Roll Number, Subject Code and a single-use Session PIN, validated by the server
- **OS Bouncer lockdown**
  - Terminates the `explorer.exe` shell (no desktop, taskbar or Start Menu)
  - Sets `DisableTaskMgr = 1` through Registry policy mutation
  - Keeps an in-memory revert log so everything is restored cleanly on exit
- **Concurrent AI proctoring**
  - OpenCV captures webcam frames and Google MediaPipe detects faces
  - **0 faces** or **more than 1 face** counts as a violation strike
  - Runs on a **daemon thread**, with the GUI polling via Tkinter `.after()` so the editor stays responsive
- **Unified IDE**
  - VS Code-style dark UI built with CustomTkinter
  - File explorer with a right-click context menu (New File, New Folder, Delete)
  - Syntax-aware editor with tabs
  - Stateful interactive terminal (tracks `cd`, streams stdout/stderr)
  - Embedded secure browser preview (`pywebview`) for locally hosted apps
- **Atomic submission**: the workspace is zipped and sent as `multipart/form-data` together with the strike count, and the lockdown is only released after the server returns `200 OK`
- **Emergency Exit** button that forfeits the exam and safely restores the system, so lab machines are never left locked

### 🧑‍🏫 Examiner Dashboard (Django Web Portal)
- Role-based access: only Examiner/Professor accounts can log in
- Exam lifecycle management: create exams, set duration, generate PINs, toggle Active/Inactive
- **Automatic triage**: submissions ranked by AI violation strikes, with colour-coded badges
- Code review with the security event log, and download of each student's full `.zip` project

---

## 🏗️ Architecture

```
┌──────────────── Student Workstation ────────────────┐        ┌──────── Examiner Server ────────┐
│                                                     │        │                                 │
│   AI Proctor Daemon (OpenCV + MediaPipe)            │        │   Django REST API               │
│            │  strikes & frames (.after polling)     │        │     /api/login/                 │
│            ▼                                        │ HTTPS  │     /api/submit/                │
│   Tkinter / CustomTkinter Kiosk UI  ───────────────────────▶ │            │                    │
│   (Editor · Terminal · Explorer · Preview)          │  JSON  │            ▼                    │
│            │                                        │        │   SQLite / PostgreSQL           │
│            ▼                                        │        │   (Student · Exam · Submission) │
│   OS Bouncer (Registry & Process Control)           │        │            ▲                    │
│                                                     │        │   Examiner Web Dashboard        │
└─────────────────────────────────────────────────────┘        └─────────────────────────────────┘
```

**Core client classes:** `ProctorIDEKiosk` (orchestrator), `WindowsBouncer`, `AIProctor`, `LoginFrame`, `ActiveExamFrame`

**Data model:** `STUDENT`, `EXAM`, `SUBMISSION`. A submission is bound by foreign keys to a valid student and a valid exam.

### Session flow
1. Student enters Roll No, Subject Code and PIN, and the client sends `POST /api/login/`
2. The server checks the exam is `is_active=True` and returns `200 OK` with a token
3. The OS Bouncer engages and the AI daemon starts
4. The student codes, runs and previews inside the kiosk
5. The student clicks **Submit Exam** and the client sends `POST /api/submit/`
6. After the server confirms the insert, the lockdown is released, the camera thread stops and the app exits

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Desktop GUI | Python 3.10, Tkinter, CustomTkinter |
| Computer Vision | OpenCV, Google MediaPipe (BlazeFace-based) |
| Embedded Browser | pywebview |
| OS Integration | `ctypes`, `winreg` (Windows Registry and process APIs) |
| Backend | Django 4.x, Django REST Framework, django-cors-headers |
| Database | SQLite (dev) / PostgreSQL (production) |
| Web Frontend | HTML5, CSS3, Bootstrap 5, Vanilla JS |
| Packaging | PyInstaller |
| Testing | `unittest`, `unittest.mock`, DRF `APITestCase` |

---

## ⚙️ Requirements

**Student workstation**
- Windows 10/11 (64-bit)
- Python 3.10 (64-bit)
- Webcam (mandatory; the exam will not start without one)
- Intel Core i3 / Ryzen 3 or better, 4 GB RAM minimum (8 GB recommended for Django/Node exams)
- Network access to the Django server (internet or intranet)

**Server**
- Python 3.10+, Django 4.x
- 2 vCPU, 4 GB RAM, 20 GB SSD minimum

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/CH-Abhinav/ProctorIDE.git
cd ProctorIDE
```

### 2. Set up the server (Examiner Dashboard)
```bash
python -m venv venv
venv\Scripts\activate

pip install django djangorestframework django-cors-headers

python manage.py migrate
python manage.py createsuperuser      # create an Examiner/Professor account
python manage.py runserver
```
Open `http://localhost:8000`, log in, and create an exam to generate a Session PIN.

### 3. Set up the client (Student Kiosk)
```bash
pip install customtkinter opencv-python mediapipe pywebview requests
python main.py                        # adjust to your entry-point filename
```

> ⚠️ **Run the client only on a machine you are prepared to lock down.** It terminates Windows Explorer and edits Registry policy. Use the **Emergency Exit** button or complete a submission to restore the desktop.

### 4. Build a standalone executable (optional)
```bash
pip install pyinstaller
pyinstaller --onefile --noconsole main.py
```

> **Known issue:** on Python 3.10, PyInstaller can crash inside `dis.py` while analysing `pywebview`. The project uses a small patch to the `HAVE_ARGUMENT` handling in the standard library's `dis.py`, which is vendored in the repo for reproducible builds. See Section 4.3 of the project report.

---

## 🧪 Testing

The test suite uses mocks for `ctypes`, `winreg`, `cv2` and `mediapipe`, so **running it does not lock down your machine or need a webcam.**

```bash
python test_bouncer.py     # OS Bouncer: lockdown, revert log, permission-fault handling
python test_proctor.py     # AI daemon: thread lifecycle, 0 / 1 / multiple face states
python test_api.py         # REST API: login handshake, invalid params, atomic submission
```

---

## 👩‍🏫 Usage

### Student
1. Launch the Proctor IDE executable
2. Enter **Subject Code**, **Roll Number** and **Session PIN**
3. Code in the editor and use the terminal (e.g. `django-admin startproject exam_project`)
4. Start a dev server (e.g. `python manage.py runserver 8080`), then preview it with:
   ```
   search http://localhost:8080
   ```
5. Click **Submit Exam** when finished

### Examiner
1. Log in to the dashboard with faculty credentials
2. Create an exam in **Exam Catalogue** and toggle it Active
3. Share the Session PIN with students
4. Review submissions ranked by strikes, then download each `.zip` and run and grade it locally

---

## 🗺️ Scope

**Non-goals for v1.0:** not a daily-driver IDE, not a cloud compiler (everything runs locally), not an autonomous adjudicator (a human examiner makes the final decision), and not a custom compiler or runtime.

**Future scope (v2.0):** migrate the client to **Tauri** (Rust backend + React/TypeScript frontend) for memory-safe OS control, a Monaco editor and a stable embedded WebView. PyQt6/PySide6 is the fallback if Python continuity is required.

---

## 🙏 Acknowledgements

Thanks to the open-source community behind Python, CustomTkinter, Django, OpenCV and Google MediaPipe, and to our peers who tested the application.

---

## 📄 License

This project was developed for academic purposes. Add a license of your choice (e.g. MIT) before distributing.
