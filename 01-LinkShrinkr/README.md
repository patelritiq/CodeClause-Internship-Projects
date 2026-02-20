# LinkShrinkr 🔗
## An Advanced URL Shortener with Analytics

[![Flask](https://img.shields.io/badge/Flask-2.0+-black.svg)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-red.svg)](https://www.sqlalchemy.org/)
[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)

A full-featured web application for URL shortening with user authentication, link management, and visit analytics. Built with Flask and SQLite.

---

## Project Overview 📊 

### Key Features
- **URL Shortening**: 6-character random short links
- **User Authentication**: Secure sign up/sign in with Bcrypt password hashing
- **Link Management**: View, edit, and delete your URLs
- **Analytics Dashboard**: Track visits with IP addresses and timestamps
- **Session Management**: Persistent login across browser sessions

### Technical Highlights
- **8 RESTful Endpoints**: Complete CRUD with authentication
- **3 Database Models**: User, URL, Visit (SQLAlchemy ORM with relationships)
- **4 HTML Templates**: Sign in, Sign up, Dashboard, Analytics
- **Bcrypt Security**: Password hashing with automatic salt generation
- **Visit Tracking**: Real-time analytics with IP logging

---

## Installation & Setup 🚀 

### Prerequisites
- Python 3.9+
- pip package manager

### Quick Start

1. **Navigate to project:**
   ```bash
   cd 01-LinkShrinkr
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run application:**
   ```bash
   python app.py
   ```

4. **Access:** Open browser to `http://localhost:5000`

---

## Usage 📖 

1. **Sign Up**: Create account with username, email, password
2. **Sign In**: Log in to access dashboard
3. **Shorten URL**: Paste long URL, click "Shorten", copy short link
4. **Manage Links**: View all URLs in dashboard, delete as needed
5. **Analytics**: Check visit statistics, IP addresses, timestamps

---

## Tech Stack 🛠️ 

- **Backend**: Flask (routing, sessions), SQLAlchemy (ORM), SQLite (database)
- **Security**: Bcrypt (password hashing), Flask sessions
- **Frontend**: HTML5, CSS3, JavaScript
- **Database**: 3 models (User, URL, Visit) with one-to-many relationships

---

## Project Structure 📁 

```
01-LinkShrinkr/
├── static/styles/          # CSS and images
├── templates/              # HTML templates (4 files)
├── app.py                  # Main Flask application
├── models.py               # Database models
├── database.db             # SQLite database
└── requirements.txt        # Dependencies
```

---

## Future Enhancements 🚧 

- Custom short URL aliases
- QR code generation
- Link expiration dates
- Click analytics graphs
- Export analytics to CSV

---

## Acknowledgments 🤝 

**Frontend Development**: [Pranjal Kumar Dwivedi](https://github.com/dps-broken) - Assisted in this project with frontend design and UI components

---

## License 📄 

MIT License

---

## Author 👨‍💻 

**Ritik Pratap Singh Patel**  
Former Python Development Intern @ Sudaku CodeClause  
**Project Date**: June-July 2024

---

*Shortening URLs, expanding possibilities.* 🔗✨
