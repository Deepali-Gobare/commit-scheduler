# Commit Scheduler

## Overview

Commit Scheduler is a Jenkins-based orchestration pipeline designed to monitor source code repositories and trigger downstream Jenkins jobs when new commits are detected.

The goal of this project is to provide a centralized scheduling and commit-monitoring mechanism instead of relying on individual webhooks for every pipeline.

---

## Problem Statement

In large projects, multiple Jenkins pipelines may exist for different applications or services.

Traditionally:

- GitHub Webhooks directly trigger Jenkins jobs.
- Each pipeline manages its own triggering mechanism.
- Scheduling and commit detection logic become distributed across multiple jobs.

This approach becomes difficult to manage as the number of repositories and pipelines increases.

---

## Solution

The Commit Scheduler acts as an upstream orchestration job.

Responsibilities:

1. Run on a predefined schedule.
2. Check repositories for new commits.
3. Determine whether a build is required.
4. Trigger appropriate downstream Jenkins jobs.
5. Avoid unnecessary builds when no code changes are present.

---

## Architecture

```text
Git Repository
      |
      v
Commit Scheduler (Upstream Job)
      |
      +------------------+
      |                  |
      v                  v
DjangoCICD         DemoCICD
(Downstream)      (Downstream)
```

## Features

- Scheduled execution using Jenkins Cron.
- Git commit detection.
- Downstream pipeline triggering.
- Parameterized execution.
- Centralized build orchestration.
- Easily extensible for multiple repositories.

## Technologies Used

- Jenkins Pipeline
- Groovy
- Git
- GitHub
- Docker (optional downstream integration)

## Development Strategy

Development is performed on the `beta` branch.

Workflow:

1. Develop and test changes in `beta`.
2. Validate scheduler behavior.
3. Create Pull Request.
4. Merge into `main` after successful testing.

This ensures production pipelines remain unaffected during development.
