# CampusFix

University IT helpdesk app built with Django and PostgreSQL.

## Setup

1. Create the database (run each line separately):

```sql
CREATE USER campusfix_user WITH PASSWORD 'campusfix123';
CREATE DATABASE campusfix_db OWNER campusfix_user;
```

2. Create and activate a virtual environment, then run:

```
pip install -r requirements.txt
python manage.py migrate
python manage.py loaddata data.json
python manage.py runserver
```