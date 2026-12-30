# Hi, I’m Arash 👋

I’m a backend developer focused on Python, API development, and relational databases. I work with Flask and FastAPI, and my main project is a FastAPI portfolio backend where I’ve built authentication, project management, and image storage features.

I’m particularly interested in how backend services behave when requests overlap, transactions fail, or an external dependency becomes unavailable.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arash-hazhir-b18a75326) [![X](https://img.shields.io/badge/X-black.svg?logo=X&logoColor=white)](https://x.com/Arash_hazhir) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:hazhirarash@gmail.com)

## Featured project

### [Portfolio API](https://github.com/hazhirarash-create/portfolio)

I’m building the backend for my own portfolio. Visitors can browse published projects and their images. Admins can manage drafts, publish projects, and upload or remove images before and after publication.

- **Authentication and authorization** — JWT access and refresh tokens, refresh token rotation, token reuse detection, session revocation on logout, and admin-only operations.
- **Project APIs** — Project CRUD, pagination with stable ordering, request validation, and public access limited to published projects.
- **Database and migrations** — SQLAlchemy models and transactions, Alembic migrations, SQLite for development and tests, and PostgreSQL integration tests for concurrent token operations.
- **Image storage** — JPEG and PNG validation, uploads and reads through `boto3` and the S3-compatible Garage service, and file metadata stored in the database.
- **Image cleanup** — A database-backed queue tracks files that still need to be removed from Garage. A command-line tool processes the queue in batches so failed cleanup jobs can be retried.
- **Login rate limiting** — A Redis sorted set and a Lua script implement an atomic sliding window, with `429 Too Many Requests` and a `Retry-After` header when the limit is reached.
- **Testing** — pytest unit, HTTP, and integration tests covering authorization, validation, concurrent refresh requests, storage failures, and retry behavior.

### What happens if I delete a project while an image is uploading?

I wrote [PostgreSQL integration tests](https://github.com/hazhirarash-create/portfolio/blob/main/tests/test_postgres_refresh_integration.py#L1570) for both lock orderings. If deletion gets the lock first, the upload can’t save its image record and cleans up the file. If the upload commits first, [the deletion code](https://github.com/hazhirarash-create/portfolio/blob/main/services/project_service.py) queues the image for cleanup in the same transaction that deletes the project.

If Garage is unavailable, the cleanup job stays in the database for another attempt. I also [test the full upload and deletion flow](https://github.com/hazhirarash-create/portfolio/blob/main/tests/test_garage_image_integration.py) against a real Garage instance.

### Database design and reliability

- **Concurrent token refreshes.** I test what happens when two requests try to rotate the same refresh token. Only one should succeed.
- **Database permissions.** I separated the PostgreSQL roles for the API and Alembic. [SQL checks](https://github.com/hazhirarash-create/portfolio/blob/main/infra/postgres/verify_permissions.sql) verify table ownership and catch both missing permissions and unexpected access.
- **Configuration.** The API and Alembic share [one function for choosing the database](https://github.com/hazhirarash-create/portfolio/blob/main/core/database_config.py). It rejects conflicting settings so a configuration mistake surfaces before migrations run.

### How I test changes

I set up [Backend CI](https://github.com/hazhirarash-create/portfolio/blob/main/.github/workflows/ci.yml) in GitHub Actions. On pull requests to `main` and pushes to `main`, five jobs run these checks.

| Job | What it checks |
| --- | --- |
| `tests` | SQLite migrations and the backend test suite with Redis |
| `postgres-integration` | PostgreSQL migrations, concurrent requests, and rollbacks |
| `postgres-permissions` | Role permissions, ownership, and repeatable setup |
| `garage-integration` | Image uploads, reads, deletion, and cleanup against Garage |
| `docker-smoke` | Image build, non-root runtime, migrations, and live HTTP responses |

The current Portfolio API Compose file defines the API and PostgreSQL services. Redis and Garage run separately. Next, I plan to move the [Docker Compose API](https://github.com/hazhirarash-create/portfolio/blob/main/compose.yaml) from SQLite to PostgreSQL using the restricted `portfolio_app` role.

## Tools I work with

| Area | Tools and technologies |
| --- | --- |
| Backend development | Python, FastAPI, Flask, Pydantic, REST APIs |
| Databases and migrations | PostgreSQL, SQLite, SQLAlchemy, Psycopg 3, Alembic |
| Rate limiting | Redis, Lua |
| Object storage | Garage, S3-compatible APIs, boto3 |
| Testing | pytest, FastAPI TestClient, unittest.mock, Postman |
| Data analysis | Pandas, NumPy |
| Development workflow | Linux, Git, GitHub, Docker, Docker Compose, GitHub Actions |

## Additional engineering experience

- **PostgreSQL and system design** — I’ve worked with query plans, indexing, transaction isolation, and concurrent database operations.
- **Containerization and deployment preparation** — I’ve set up FastAPI, PostgreSQL, Redis, and Garage as a multi-service Docker Compose stack for deployment preparation. I use health checks, persistent volumes, and smoke tests to verify the setup before deployment.
- **Open-source collaboration** — I’ve contributed to Python and backend open-source projects through GitHub issues, pull requests, and code reviews.

## 🎯 What I’m focused on

- Improving my backend architecture skills by building practical personal projects
- Learning advanced Python and API patterns
- Contributing to open source

## 🌱 Currently learning

I’m deepening my knowledge of FastAPI, database optimization, and system design fundamentals.

## ✨ How I work

I learn quickly and enjoy solving problems with a team. I’m particularly drawn to real-world challenges that help me keep growing as a developer.

## 💻 Tech stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi) ![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white) ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

<details>
<summary>📊 GitHub stats and trophies</summary>

![GitHub stats](https://github-readme-stats.vercel.app/api?username=hazhirarash-create&theme=dark&hide_border=false&include_all_commits=true&count_private=true)<br/>
![GitHub streak](https://nirzak-streak-stats.vercel.app/?user=hazhirarash-create&theme=dark&hide_border=false)<br/>
![Languages on GitHub](https://github-readme-stats.vercel.app/api/top-langs/?username=hazhirarash-create&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

### 🏆 GitHub trophies

![GitHub trophies](https://github-profile-trophy.vercel.app/?username=hazhirarash-create&theme=radical&no-frame=false&no-bg=false&margin-w=4)

</details>

---
[![](https://visitcount.itsvg.in/api?id=hazhirarash-create&icon=0&color=0)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
