# Zero-Trust Behavioral System

A Flask-based security system implementing **Zero Trust principles** with behavioral analysis, OTP verification, risk-based access control, and secure file encryption/decryption.

---

## 🚀 Features
- **User Authentication**
  - Secure password hashing with `werkzeug.security`
  - OTP verification via **SendGrid email integration**
  - Session management with concurrency checks
- **Risk Analysis**
  - Failed login attempt tracking
  - Time anomaly detection (unusual login hours)
  - Typing speed & pattern analysis (bot detection, paste detection)
  - Device fingerprinting (OS + browser)
  - IP-based geolocation & blocking
- **Zero Trust Enforcement**
  - Risk levels: Low, Medium, High
  - Medium → OTP required  
  - High → Account temporarily locked
- **File Security**
  - Encrypt and decrypt files using **Fernet symmetric encryption**
  - Each user can generate their own unique encryption key
  - Files stored safely in `uploads/` directory
  - Only the correct key can unlock the file contents
- **Admin Dashboard**
  - View login logs with risk levels
  - Track blocked IPs and banned users
  - Daily login statistics & alerts
- **REST API Endpoints**
  - `POST /api/login` — Risk check login  
  - `GET /api/logs` — Retrieve login logs  
  - `GET /api/users` — List all users  
  - `GET /api/stats` — Dashboard statistics  
  - `POST /api/ban` — Ban a user  
  - `POST /api/unban` — Unban a user  
  - `POST /api/unblock-ip` — Unblock an IP  

---

## 📂 Project Structure
- `app.py` → Main Flask application
- `templates/` → HTML templates (login, register, dashboard, portal, admin)
- `uploads/` → File upload directory (encrypted files stored here)
- `database.db` → SQLite database
- `init_db.py` → Database initialization
- `static/` → CSS/JS assets
- `requirements.txt` → Dependencies list

---

## ⚙️ Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Swetha-ks/Zero-Trust-Behaviorial-System.git
   cd Zero-Trust-Behaviorial-System
2. pip install -r requirements.txt
3. SENDGRID_API_KEY=your_sendgrid_api_key
SENDER_EMAIL=your_verified_sender_email
API_KEY=your_api_key_for_rest_api
4. python app.py
