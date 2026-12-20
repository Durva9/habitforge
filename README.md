# HabitForge 🚀

**Build better habits. Stay consistent. Earn rewards.**

HabitForge is a gamified habit-tracking web application that helps users develop positive routines, track daily progress, maintain streaks, and stay motivated through experience points (XP), levels, and achievement badges.

Built with Python and Flask, HabitForge provides a personalized space to create habits, monitor consistency, and visualize progress over time.

## ✨ Features

### 🔐 User Authentication
- Create an account using a username, email, and password.
- Log in using registered credentials.
- Secure password hashing with Flask-Bcrypt.
- Session-based authentication.
- Individual habit data associated with each user.

### 📋 Habit Management
- Create new habits with custom names and icons.
- Edit existing habits.
- Delete habits.
- Set habit frequency to daily or selected days of the week.
- Configure a reminder time for each habit.
- View habits scheduled for the current day.

### 🔥 Streak Tracking
- Track consecutive days of habit completion.
- Maintain current streaks and longest streaks.
- Automatically reset streaks when scheduled consistency is missed.
- Celebrate milestones such as 7-day and 30-day streaks.

### 🎮 Gamification System

HabitForge makes habit-building more engaging through a reward system.

- Earn **10 XP** for every completed habit.
- Earn bonus XP for reaching streak milestones:
  - 7-day streak: +50 XP
  - 30-day streak: +200 XP
- Progress through levels as XP accumulates.
- Level-up requirements increase with each level.

### 🏆 Achievement Badges

Unlock badges as you reach important milestones.

| Badge | Achievement |
|---|---|
| First Step | Complete your first habit |
| Week Warrior | Maintain a 7-day streak |
| Unstoppable | Maintain a 14-day streak |
| Month Master | Maintain a 30-day streak |
| Half Century | Complete 50 habits |
| Century Club | Complete 100 habits |
| Level 5 | Reach Level 5 |
| Level 10 | Reach Level 10 |

### 📊 Progress Dashboard
- View total XP earned.
- Track your current level.
- Monitor total habit completions.
- View your best streak.
- Check your weekly habit completion activity.
- Monitor your overall completion rate.
- Track unlocked achievements.

### 📅 Weekly Progress
- View habit completion activity across the last seven days.
- Identify consistency patterns.
- Monitor progress through weekly statistics.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| Flask-SQLAlchemy | Database ORM |
| SQLite | Database storage |
| Flask-Bcrypt | Password hashing |
| Flask-CORS | Cross-origin resource sharing |
| HTML | Page structure |
| CSS | Styling and responsive interface |
| JavaScript | Frontend interactions and API communication |

## 📂 Project Structure

```text
habitforge/
│
├── app.py                 # Flask application and API routes
│
├── requirements.txt       # Python dependencies
│
├── instance/              # SQLite database storage
│
├── static/                # Static frontend assets
│
├── templates/             # HTML templates
│
└── README.md              # Project documentation
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Python 3.9 or higher
- pip
- Git
- A modern web browser

### 1. Clone the Repository

```bash
git clone https://github.com/Durva9/habitforge.git
```

### 2. Navigate to the Project Directory

```bash
cd habitforge
```

### 3. Create a Virtual Environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

The project dependencies include:

```text
flask>=3.0.0
flask-sqlalchemy>=3.1.1
flask-bcrypt>=1.0.1
flask-cors>=4.0.0
```

### 5. Run the Application

```bash
python app.py
```

The Flask development server runs at:

```text
http://127.0.0.1:5000
```

Open the address in your browser to access HabitForge.

### 6. Create an Account

Register using a username, email address, and password. After registration, you can start creating and tracking your habits.

## 🗄️ Database

HabitForge uses SQLite with Flask-SQLAlchemy to manage application data.

The database tables include:

| Table | Description |
|---|---|
| `users` | Stores user account information |
| `habits` | Stores user-created habits and streak information |
| `habit_logs` | Records completed habits and XP earned |
| `user_stats` | Stores XP, levels, and completion statistics |
| `badges` | Stores available achievement definitions |
| `user_badges` | Tracks achievements unlocked by users |

The database tables are created automatically when the application starts. Initial achievement badges are also seeded automatically.

## 🧮 XP and Level System

HabitForge uses an increasing XP requirement to make progression more challenging.

The XP required for the next level is calculated using:

```python
int(100 * (level ** 1.5))
```

Each completed habit normally earns 10 XP, with additional rewards for selected streak milestones.

This encourages users to maintain consistency and gradually improve their routines.

## 🔒 Security Notes

- User passwords are hashed using Flask-Bcrypt.
- Authenticated API endpoints use session-based authentication.
- Habit operations are restricted to the authenticated user's records.
- SQLite is used for local database storage.

**Before deploying publicly:** configure a strong secret key using an environment variable, disable Flask debug mode, configure secure session cookies and review CORS settings. The current source contains a development secret key and runs with debug mode enabled.

## 🎯 Learning Objectives

This project demonstrates practical implementation of:

- Python Flask application development.
- REST API development.
- User authentication and session management.
- Password hashing.
- Relational database design.
- SQLAlchemy ORM operations.
- CRUD operations.
- Habit streak calculations.
- Gamification and XP progression.
- Achievement and badge systems.
- Weekly progress calculations.
- Frontend and backend integration.

## 🚀 Future Enhancements

Potential improvements include:

- Email and push notifications for reminders.
- Calendar-based habit tracking.
- Habit categories and personalized recommendations.
- Monthly and yearly analytics.
- Data visualization with interactive charts.
- Dark mode and additional themes.
- Habit-sharing and community challenges.
- Exportable progress reports.
- Cloud deployment and database migration.
- Mobile application support.


---

⭐ If you find HabitForge useful, consider giving the repository a star!
