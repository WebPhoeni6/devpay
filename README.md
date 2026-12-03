# DevPay

Invoicing and payments SaaS: manage clients, create invoices and collect payments through Paystack.

## Stack
- **Backend:** Django REST Framework, SimpleJWT, PostgreSQL
- **Frontend:** React, Vite, Tailwind CSS
- **Infra:** Docker, GitHub Actions, AWS (ECR + EC2)

## Run locally
You need Python 3.11, Node.js and a PostgreSQL database.

```bash
# Backend
cd backend
python -m venv env && source env/bin/activate
pip install -r requirements.txt
cp .env.example .env        # set SECRET_KEY, DATABASE_URL (your local database) and Paystack test keys
python manage.py migrate
python manage.py runserver

# Frontend (second terminal)
cd frontend
npm install
echo "VITE_API_URL=http://localhost:8000/api" > .env
npm run dev
```

API docs: `/api/docs/` (Swagger) and `/api/redoc/`. More in [`backend/docs`](backend/docs/overview.md).

## Deployment
Pushes to `main` run tests, build images and deploy to EC2.
