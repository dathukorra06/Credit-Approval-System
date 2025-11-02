# Credit Approval System

This repository contains a Django + DRF app that implements a credit approval system with background import tasks and Docker support.

Quick start (Docker):

1. Copy `.env.sample` to `.env` and adjust values if needed.
2. Build and start services:

```powershell
docker-compose up --build
```

3. Run migrations (in a new terminal):

```powershell
docker compose exec web python manage.py migrate
```

4. To import initial Excel files (place them into the project folder or mount a volume), run a Django management command or call the Celery tasks. Example (inside web container):

```powershell
# inside container
python -c "from loans.tasks import import_customer_data, import_loan_data; import_customer_data.delay('customer_data.xlsx'); import_loan_data.delay('loan_data.xlsx')"
```

APIs are available under `/api/`:
- POST /api/register
- POST /api/check-eligibility
- POST /api/create-loan
- GET  /api/view-loan/<loan_id>
- GET  /api/view-loans/<customer_id>

Notes:
- A Celery worker is included (service `worker`) and Redis is used as broker.
- This scaffold includes basic implementations of the requested endpoints and a background import task. You may extend the scoring and validations as needed.
