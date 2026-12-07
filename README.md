# CUTS – Campus Unified Ticketing System

A help-desk and ticketing platform designed for Maseno University. Students and staff across all schools raise support tickets in one place; support teams triage, assign and resolve them, with a knowledge base, real-time updates and reports.

## Features
- **Tickets:** create, categorise, filter, assign and track support requests with role-based permissions
- **Knowledge base** with rich-text articles (TipTap editor, Markdown rendering) so users can solve common issues themselves
- **Real-time notifications** over WebSockets (Django Channels + Redis)
- **Background jobs** (Celery) for emails and scheduled tasks
- **Reports & dashboards** with charts and data grids for support managers
- **Accounts** with authentication and per-role access

## Tech stack
**Backend:** Python · Django · Django REST Framework · PostgreSQL · Redis · Celery · Channels
**Frontend:** React · Vite · Redux Toolkit · Material UI (incl. Data Grid, Date Pickers) · React Hook Form + Yup · Recharts · TipTap
**Infra:** Docker Compose (Postgres, Redis)

## Getting started
**1. Database and Redis**
```bash
docker compose up -d postgres redis
```
**2. Backend**
```bash
cd backend
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp ../.env.example .env        # set DB_USER, DB_PASSWORD, etc.
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver     # http://localhost:8000/api/
```
**3. Frontend**
```bash
cd frontend
npm install
npm run dev                    # http://localhost:3000 (proxies /api)
```

## Project structure
```
backend/
  cuts/           project settings, ASGI/WSGI
  accounts/       users and roles
  tickets/        ticket models, permissions, filters, signals, Celery tasks
  kb/             knowledge-base articles
  notifications/  real-time notifications
  reports/        reporting endpoints
frontend/src/
  features/ store/ services/ components/
```

## Author
**David Baraka Nyongesa** · [Portfolio](https://david-baraka.vercel.app) · daveeybaraka@gmail.com
