# Recipe Master 🍲

Recipe Master is a simple and intuitive recipe management app built with **Django** (backend) and **React.js** (frontend). Users can **add new recipes** and **view all recipes** in a clean and organized interface.

---

## Features

- **Add Recipe:** Add new recipes with title, ingredients, and steps.  
- **View Recipes:** Browse all added recipes easily.  
- **Responsive Design:** Works on desktop and mobile devices.  

---

## Tech Stack

- **Backend:** Django (Python)  
- **Frontend:** React.js  
- **Database:** SQLite (default)  

---

## Setup Instructions

### Frontend (React.js)
```bash
cd frontend
cd recipe_app

npm install
npm start
cd recipe    - (backend)
python -m venv venv
# Activate virtual environment
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
