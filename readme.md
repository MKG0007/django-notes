# 🚀 Django Setup and Basics  

This guide covers **Django installation, project creation, file structure, and basic setup** for templates and static files.  

---

## ⚙️ Installation & Setup  

### Step 1: Create a Virtual Environment  
- **With uv**  
```bash
uv venv
Without uv

bash
Copy code
python -m venv .venv
Step 2: Activate Virtual Environment
bash
Copy code
.venv\Scripts\activate
Step 3: Install Django
With uv

bash
Copy code
uv pip install Django
Without uv

bash
Copy code
python -m pip install Django
Step 4: Create a Project
bash
Copy code
django-admin startproject projectName
Step 5: Run the Development Server
bash
Copy code
cd projectName
python manage.py runserver
📂 File Structure
bash
Copy code
projectName/
│── manage.py              # Root level
│── projectName/           # Main project folder
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   ├── wsgi.py
│
│── .venv/                 # Virtual environment files
Root level → Files alongside manage.py.

Project level → Inside the projectName/ folder (business logic, settings, routing).

📝 Views in Django
Example: Simple View
python
Copy code
from django.http import HttpResponse
from django.shortcuts import render

def home(request):
    return HttpResponse("Hello World")
Adding URL Path (urls.py)
python
Copy code
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name="home"),
]
🎨 Templates and Static Files
At the root level, create two folders:

templates/ → contains all HTML files.

static/ → contains CSS, JS, and media files.

1. Configure Templates in settings.py
Django automatically detects templates/ if placed correctly.

2. Load Static Files in HTML
html
Copy code
{% load static %}
<link rel="stylesheet" href="{% static 'style.css' %}">
3. Configure Static Path in settings.py
python
Copy code
import os

STATIC_URL = '/static/'
STATICFILES_DIRS = [os.path.join(BASE_DIR, 'static')]
✅ Summary
Create and activate a virtual environment.

Install Django and create a project with django-admin.

Understand root level (manage.py) vs project level (settings.py, urls.py, etc.).

Define views and map them in urls.py.

Use templates/ for HTML and static/ for CSS/JS/media files.

Configure settings.py to properly load static files.

