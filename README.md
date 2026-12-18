# 📚 Success Journal – Academic & Lifestyle Planner

### Plan Your Academics. Track Your Habits. Make Every Day Count.

**Success Journal** is a full-stack web application developed to bring academic organization and personal lifestyle management into one centralized platform. It helps students manage assignments, organize notes, plan daily and weekly activities, and monitor everyday wellness habits.

The application also integrates **Google Gemini AI** to provide an interactive assistant for academic queries, productivity guidance, and general wellness suggestions.

Rather than using separate tools for studying, planning, and tracking personal routines, Success Journal provides an integrated workspace designed to encourage consistency, organization, and balanced productivity.

---

## ✨ Project Highlights

- 📖 Centralized academic management.
- 📅 Daily task management and weekly scheduling.
- 📝 Digital notes organization.
- 💧 Daily water intake tracking.
- 😴 Sleep duration and quality tracking.
- 🏋️ Workout and exercise tracking.
- 🤖 AI-powered conversational assistant using Google Gemini.
- 🗄️ MySQL database integration for persistent data storage.
- 🔄 CRUD operations for managing application records.

---

## 🚀 Features and Functional Modules

### 1. Academic Management

A dedicated workspace for organizing academic responsibilities and keeping track of important tasks.

**Assignment Tracker**
- Add assignments with titles, descriptions, and due dates.
- View saved assignments.
- Edit existing assignment details.
- Delete completed or unnecessary records.

**Notes Management**
- Create and save notes.
- Organize academic information using titles and content.
- Edit and delete existing notes.
- Retrieve previously saved notes.

**Daily To-Do List**
- Add daily tasks.
- View pending activities.
- Remove tasks when they are no longer required.

**Weekly Planner**
- Schedule activities against specific dates.
- View tasks organized by the current week.
- Maintain a structured weekly schedule.
- View scheduled activities through a calendar-oriented interface.

### 2. Lifestyle Management

The lifestyle section helps users record everyday activities and monitor personal routines.

**Water Intake Tracker**
- Record daily water consumption.
- View previously recorded entries.
- Update or delete records.
- Maintain a history of hydration activity.

**Sleep Tracker**
- Record sleep duration.
- Track sleep quality.
- View historical sleep records.
- Edit and delete existing entries.

**Workout and Exercise Tracker**
- Record exercise activities.
- Maintain workout dates and duration.
- Add additional workout notes.
- Edit and remove workout records.

### 3. AI-Powered Personal Assistant

The application integrates Google's Gemini generative AI model through the Google Generative AI Python SDK.

The assistant provides a conversational interface that can be used for:

- Academic questions and study-related assistance.
- Productivity and planning suggestions.
- General wellness-related recommendations.
- Interactive question-and-answer conversations.

The chatbot communicates with the Flask backend through an application endpoint, which processes user messages and returns generated responses to the interface.

### 4. Database Management

MySQL is used as the relational database for storing application information.

The backend uses `mysql.connector` to establish database connections and execute SQL operations.

Application modules use database queries to:
- Insert new records.
- Retrieve stored information.
- Update existing records.
- Delete selected records.

This allows academic and lifestyle information to remain available across application sessions.

---

## 🏗️ System Architecture

Success Journal follows a client-server architecture.

The frontend provides the user interface, Flask handles application routes and business logic, MySQL manages persistent records, and the Gemini API provides AI-generated responses.

```mermaid
flowchart TD
    A[User] --> B[Web Interface]
    B --> C[HTML / CSS / JavaScript]
    C --> D[Flask Backend]
    D --> E[Academic Modules]
    D --> F[Lifestyle Modules]
    E --> G[MySQL Database]
    F --> G
    D --> H[Gemini AI Integration]
    H --> I[Google Gemini API]
    I --> D
    D --> B
```

### Application Workflow

1. The user interacts with the web application.
2. The frontend sends requests to the Flask application.
3. Flask processes the requested operation.
4. Database-related operations are handled through MySQL Connector.
5. For chatbot requests, the backend communicates with the Gemini API.
6. The application returns the relevant data or generated response to the user interface.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, Flask |
| Database | MySQL |
| Database Connectivity | MySQL Connector |
| AI Integration | Google Gemini API |
| AI SDK | Google Generative AI Python SDK |
| Version Control | Git, GitHub |
| Development Environment | Visual Studio Code |

---

## 📂 Project Structure

```text
Success-Journal-Academics-Lifestyle-Planner/
│
├── static/
│   └── css/
│
├── templates/
│   └── Application HTML templates
│
├── chatbot/
│   └── Chatbot-related files
│
├── app.py
│   └── Main Flask application
│
├── db_connection.py
│   └── MySQL database connection
│
├── apiapcheck.py
│   └── Chatbot-related application file
│
├── .env.example
│   └── Example environment configuration
│
├── .gitignore
│
├── README.md
│
└── Success Journal Demo Video.mp4
```

*This is a simplified representation of the repository. Refer to the source folders for the complete file structure.*

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.x
- MySQL Server
- MySQL Workbench (optional)
- Git
- Visual Studio Code
- A Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/riyaaa123-ui/Success-Journal-Academics-Lifestyle-Planner.git
```

Move into the project directory:

```bash
cd Success-Journal-Academics-Lifestyle-Planner
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```cmd
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install Flask mysql-connector-python google-generativeai python-dotenv
```

### 4. Configure MySQL

1. Start your MySQL server.
2. Create a database named `assignment_tracker`.
3. Prepare the database tables required by the application.
4. Configure your database connection using environment variables.

The database connection currently uses:
- Host: `localhost`
- Username: `root`
- Database: `assignment_tracker`

Set your own database password using the `DB_PASSWORD` environment variable.

### 5. Configure Gemini API

Generate an API key through Google AI Studio.

Store it in your local `.env` file:

```env
GEMINI_API_KEY=your_gemini_api_key
DB_PASSWORD=your_mysql_password
```

**Security:** Keep `.env` private. The application source should read the Gemini key using `os.getenv("GEMINI_API_KEY")`; never hardcode or commit API keys.

### 6. Run the Application

```bash
python app.py
```

Open the application in your browser:

```text
http://127.0.0.1:5000/
```

---

## 🎥 Project Demonstration

A demonstration video of the application is available in the repository.

[▶️ Watch the Success Journal Demo Video](./Success%20Journal%20and%202%20more%20pages%20-%20Personal%20-%20Microsoft_%20Edge%202024-12-19%2001-01-30.mp4)

---

## 🔮 Future Enhancements

Potential improvements for future versions include:

- User authentication and personalized dashboards.
- Automated assignment and deadline reminders.
- Calendar integration.
- Advanced productivity analytics.
- Habit streaks and progress visualizations.
- More personalized AI-powered study assistance.
- Improved mobile responsiveness.
- Cloud deployment and scalable database hosting.

---

## 👥 Project Development and Contribution

Success Journal was developed as a collaborative academic group project.

The project involved building an integrated web application that combines academic planning, lifestyle tracking, database-driven functionality, and AI assistance.

**My individual contribution:**  
My work on this project involved contributing to the software development and application integration process, including the development and organization of application components, frontend and backend functionality, database connectivity, and integration of the application's features.

The project provided practical experience in full-stack web development, relational database management, API integration, and collaborative software development.

---

## 🎯 Project Objective

The objective of Success Journal is to make academic organization and lifestyle management more structured and accessible through a single digital platform.

By combining productivity tools, personal activity tracking, and generative AI assistance, the project explores how full-stack web technologies can support better everyday planning.

**Success Journal — Organize Your Goals. Build Better Habits. Track Your Progress.**
