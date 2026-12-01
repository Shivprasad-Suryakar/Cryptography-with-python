I deployed this project using Amazon ECR (Elastic Container Registry) and ECS (Elastic Container Service).

LinkedIn post: https://lnkd.in/p/dF54GG6q

Docker Registry: `docker pull prasad1212/cryptographywithpython:latest`

# 🔐 Cryptography-with-Python

A modern security and cryptography dashboard that supports more than 15 encryption and decryption algorithms.

## 🚀 Features
- **15+ Algorithms:** AES-256, Fernet, DES, Triple DES, Blowfish, Base64, Caesar Cipher, and more.
- **Modern UI:** A professional dark-themed dashboard based on glassmorphism design principles.
- **Audit Logging:** Records encryption and decryption activities performed in the system.
- **Brute-Force Analysis:** Analyzes password strength and estimated attack time.
- **Drag and Drop:** Provides simple drag-and-drop file handling.

## 🛠️ Technology Stack
- **Backend:** Python (Flask Framework)
- **Security:** `cryptography`, `PyCryptodome`, `hashlib`
- **Frontend:** HTML5, CSS3 (Glassmorphism), JavaScript

## 📦 Installation Steps

1. Clone the repository:

   `git clone https://github.com/Shivprasad-Suryakar/Cryptography-with-python.git`

2. Install the dependencies:

   `pip install flask cryptography pycryptodome`

3. Run the application:

   `python main.py`

## 👤 Author
Shivprasad Suryakar

### 1. Project Overview
This project is a web-based cryptographic security console built with Python and Flask. It allows users to perform encryption and decryption operations using 15 different algorithms and track activity through audit logs.

### 2. File Organization

**Frontend (Views):**

- `dashboard_view.py`: The main landing page containing cards for the available features.
- `encryption_page.py` / `decrypt_view.py`: Input forms with drag-and-drop support.
- `result_view.py`: Displays results with copy-to-clipboard functionality.
- `audit_view.py`: Displays system logs in a table format.
- `theme_styles.py`: Contains the global CSS for a unified dark, cyber-style appearance.

**Backend (Engine):**

- `main.py`: The Flask server that handles URL routing.
- `crypto_engine.py`: Contains the implementation of more than 15 encryption algorithms.
- `decrypt_engine.py`: Handles decryption logic for all supported algorithms.
- `logger.py`: Manages the `audit_history.log` file.
- `validator.py`: Ensures key strength and input integrity.

### 3. Technologies Used

- **Flask:** Web framework used for the server.
- **Cryptography and PyCryptodome:** Core libraries for AES, DES, Blowfish, Fernet, and other algorithms.
- **Hashlib:** Used for hashing algorithms such as MD5 and SHA-256.
- **Standard Python Modules:** `secrets` for random salts, `math` for brute-force timing calculations, and `os` for file handling.

## 🐳 Docker Usage

```bash
docker pull prasad1212/cryptographywithpython

docker run -d --name imagename -p 5000:5000 prasad1212/cryptographywithpython

docker ps
docker images
