# 07 - Celery and Background Jobs

## Why Background Jobs Exist

HTTP requests should be fast. Some work is slow or periodic:

- fetching external APIs
- running the full pipeline
- scoring many posts
- evaluating signal accuracy later
- computing mood snapshots

Celery lets this work run outside the request-response cycle.

## Celery Components

### Broker

Queue where tasks are sent. This project uses Redis.

### Worker

Process that consumes tasks and executes them.

### Beat

Scheduler that periodically sends tasks to the broker.

## Celery Bootstrap

From `config/celery.py`:

```python
app = Celery("crowdsignal")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()
```

### Syntax explanation

`Celery("crowdsignal")` creates the Celery app.

`config_from_object(...)` loads Celery settings from Django settings.

`namespace="CELERY"` means Celery reads settings that start with `CELERY_`.

`autodiscover_tasks()` finds `tasks.py` files in installed Django apps.

## Shared Task

Example from `apps/pipeline/tasks.py`:

```python
@shared_task(name="pipeline.run_pipeline")
def run_pipeline() -> None:
    ...
```

### Syntax explanation

`@shared_task` registers the function as a Celery task.

`name="pipeline.run_pipeline"` gives the task a stable name used in schedules.

## Scheduled Tasks

From settings:

```python
CELERY_BEAT_SCHEDULE = {
    "pipeline-run-every-15min": {
        "task": "pipeline.run_pipeline",
        "schedule": timedelta(minutes=15),
    },
    "signals-evaluate-accuracy-hourly": {
        "task": "signals.evaluate_accuracy",
        "schedule": timedelta(hours=1),
    },
}
```

Meaning Celery Beat periodically sends those tasks.

## Overlap Protection

From pipeline task:

```python
if not cache.add(PIPELINE_LOCK_KEY, "1", timeout=PIPELINE_LOCK_TIMEOUT_SECONDS):
    logger.warning("Pipeline already running; skipping overlapping run")
    return
```

### Explanation

`cache.add()` only succeeds if the key does not exist. This prevents two pipeline runs from overlapping.

## Accuracy Evaluation

`signals.evaluate_accuracy` checks old signals and compares prediction against later price movement.

This is a good jury answer for "how do you know if signals are good?"

## What To Say To Jury

"Celery separates slow and periodic work from API requests. Beat schedules tasks, Redis queues them, and workers execute them. The pipeline task has a cache lock to prevent overlapping executions."
