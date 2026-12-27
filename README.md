# Django + Celery + Redis, minimal

A small, Dockerised Django project with background jobs already wired up: Celery for the work, Redis as the queue, and Celery Beat ready for schedules. It includes Terraform and a GitHub Actions workflow for AWS ECS.

Use it as a starting point, or to see how the pieces fit together.

## Quick start

You need [Docker](https://docs.docker.com/get-docker/) with Compose.

```bash
git clone https://github.com/buddhiraz/Django-Celery-Redis-Minimal.git
cd Django-Celery-Redis-Minimal
docker compose up --build
```

Open <http://localhost:8000> and click **Start the Task**. The page responds immediately while a 5-second job runs in the background.

Stop everything with `docker compose down`.

## How it works

```mermaid
flowchart LR
    B[Browser] -->|start task| D[Django]
    D -->|enqueue| R[(Redis)]
    S[Celery Beat] -->|scheduled jobs| R
    R --> W[Celery worker]
    W -->|result| R
    D -->|check status| R
```

1. Django calls `my_long_task.delay(5)` and returns a task ID straight away.
2. Redis holds the job until a Celery worker picks it up.
3. The worker stores the result in Redis, and the page checks its status by task ID.

| URL | What it does |
|---|---|
| `/` | Demo page |
| `/trigger-task/` | Queues the job and returns its `task_id` |
| `/check-task-status/<task_id>/` | Returns the job's current status |

## Add your own task

Define it in `myapp/tasks.py`:

```python
from celery import shared_task

@shared_task
def add(x, y):
    return x + y
```

Call it from a view:

```python
result = add.delay(4, 6)
result.id  # use this to check the status later
```

Restart the containers after changing a task, because Celery workers don't reload code.

### Run it on a schedule

No schedules are defined by default. Add one to `celery_example/settings.py`:

```python
CELERY_BEAT_SCHEDULE = {
    "add-every-minute": {
        "task": "myapp.tasks.add",
        "schedule": 60.0,
        "args": (4, 6),
    },
}
```

## Configuration

| Variable | Default |
|---|---|
| `CELERY_BROKER_URL` | `redis://redis:6379/0` |
| `CELERY_RESULT_BACKEND` | `redis://redis:6379/0` |
| `PUBLIC_IP` | Unset. Added to `ALLOWED_HOSTS` when present |

Containers reach Redis at `redis:6379`. From your own machine it is `localhost:6380`.

## AWS ECS

`terraform/` defines the VPC, subnets, security group, ECS cluster, Fargate service and CloudWatch logs. `.github/workflows/deploy.yml` builds the image, pushes it to ECR and applies the Terraform.

**Create these first:**

- An S3 bucket and DynamoDB table for Terraform state
- An ECR repository
- An IAM role named `ecsTaskExecutionRole`
- Repository secrets `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`

Set your own bucket, table and repository names in the workflow's `env` block and in `terraform/main.tf`.

**To deploy,** push to `main` with `DEPLOY` in the commit message. The check ignores case, so any message containing "deploy" triggers it. Other pushes skip the job. AWS resources cost money while they run.

## Before using this in production

This is a demo configuration. At minimum:

- Set your own `SECRET_KEY`, turn off `DEBUG` and restrict `ALLOWED_HOSTS`
- Replace `runserver` with a production server such as Gunicorn
- Restrict the security group, which currently opens every TCP port, including Redis, to the internet
- Replace SQLite with a managed database, since container storage is temporary

## Troubleshooting

- **Task stays `PENDING`:** check that a worker is running with `docker compose logs celery`. Celery also reports `PENDING` for task IDs it doesn't know.
- **Port already in use:** change the host side of the port mapping in `docker-compose.yml`, for example `"8001:8000"`.

## License

[MIT](LICENSE)
