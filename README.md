# Hi, I’m Arash 👋

I build REST APIs in Python with FastAPI and Flask. I’m especially interested in what happens when two requests change the same data or a service goes offline halfway through an operation.

[LinkedIn](https://www.linkedin.com/in/arash-hazhir-b18a75326/) · [Email](mailto:hazhirarash@gmail.com) · [X](https://x.com/Arash_hazhir)

## [Portfolio API](https://github.com/hazhirarash-create/portfolio)

I’m building the backend for my own portfolio. Visitors can browse published projects and their images. I use the admin API to manage drafts, upload images, and publish projects.

**What happens if I delete a project while an image is uploading?**

I wrote [PostgreSQL integration tests](https://github.com/hazhirarash-create/portfolio/blob/main/tests/test_postgres_refresh_integration.py#L1570) for both possible outcomes. If deletion gets the lock first, the upload can’t save its image record and cleans up the file. If the upload commits first, [the deletion code](https://github.com/hazhirarash-create/portfolio/blob/main/services/project_service.py) queues the image for cleanup in the same transaction that deletes the project.

If Garage is unavailable, the cleanup job stays in the database for another attempt. I also [test the full upload and deletion flow](https://github.com/hazhirarash-create/portfolio/blob/main/tests/test_garage_image_integration.py) against a real Garage instance.

### Other problems I’ve worked on

- **Authentication.** I implemented JWT refresh token rotation and reuse detection. My concurrency tests check that only one of two simultaneous refresh attempts succeeds.
- **Login rate limiting.** I used a Redis sorted set and a Lua script to check and update the sliding window atomically. Clients that hit the limit receive HTTP `429` and a `Retry-After` header.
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

**Next up** — I plan to move the [Docker Compose API](https://github.com/hazhirarash-create/portfolio/blob/main/compose.yaml) from SQLite to PostgreSQL using the restricted `portfolio_app` role.

## Tools I use

| Area | Tools |
| --- | --- |
| APIs | Python, FastAPI, Flask, Pydantic |
| Databases | PostgreSQL, SQLite, SQLAlchemy, Psycopg 3, Alembic |
| Rate limiting and storage | Redis, Lua, Garage, boto3 |
| Testing and CI | pytest, FastAPI TestClient, Docker, Docker Compose, GitHub Actions |
| Development | Linux, Git, Postman |

<details>
<summary>GitHub activity and trophies</summary>

![GitHub stats](https://github-readme-stats.vercel.app/api?username=hazhirarash-create&theme=dark&hide_border=false&include_all_commits=true&count_private=true)<br/>
![GitHub streak](https://nirzak-streak-stats.vercel.app/?user=hazhirarash-create&theme=dark&hide_border=false)<br/>
![Languages on GitHub](https://github-readme-stats.vercel.app/api/top-langs/?username=hazhirarash-create&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

### GitHub trophies

![GitHub trophies](https://github-profile-trophy.vercel.app/?username=hazhirarash-create&theme=radical&no-frame=false&no-bg=false&margin-w=4)

</details>
