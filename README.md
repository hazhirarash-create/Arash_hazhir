# Hi, I’m Arash 👋

I’m a backend developer focused on Python, API development, and relational databases. I work with Flask and FastAPI, and my main project is a FastAPI portfolio backend where I’ve built authentication, project management, and image storage features.

I’m particularly interested in how backend services behave when requests overlap, transactions fail, or an external dependency becomes unavailable.

## Featured project

### [Portfolio API](https://github.com/hazhirarash-create/portfolio)

A FastAPI backend for managing portfolio projects and their images. Visitors can browse published projects and view their images. Admins can manage projects and upload or remove images, including images on draft projects.

- **Authentication and authorization** — JWT access and refresh tokens, refresh token rotation, token reuse detection, session revocation on logout, and admin-only operations.
- **Project APIs** — Project CRUD, pagination with stable ordering, request validation, and public access limited to published projects.
- **Database and migrations** — SQLAlchemy models and transactions, Alembic migrations, SQLite for development and tests, and PostgreSQL integration tests for concurrent token operations.
- **Image storage** — JPEG and PNG validation, uploads and reads through `boto3` and the S3-compatible Garage service, and file metadata stored in the database.
- **Image cleanup** — A database-backed queue tracks files that still need to be removed from Garage. A command-line tool processes the queue in batches so failed cleanup jobs can be retried.
- **Login rate limiting** — A Redis sliding window implemented with Lua, with `429 Too Many Requests` and a `Retry-After` header when the limit is reached.
- **Testing** — pytest unit, HTTP, and integration tests covering authorization, validation, concurrent refresh requests, storage failures, and retry behavior.

## Tools I work with

| Area | Tools and technologies |
| --- | --- |
| Backend development | Python, FastAPI, Flask, Pydantic, REST APIs |
| Databases and migrations | PostgreSQL, SQLite, SQLAlchemy, Alembic |
| Rate limiting | Redis, Lua |
| Object storage | Garage, S3-compatible APIs, boto3 |
| Testing | pytest, FastAPI TestClient, unittest.mock |
| Development workflow | Linux, Git, GitHub, Docker, Docker Compose |

## Additional engineering experience

- **PostgreSQL and system design** — Worked with query plans, indexing, transaction isolation, and concurrent database operations. Tested how the authentication flow behaves when multiple requests attempt to rotate the same refresh token.
- **Containerization and deployment preparation** — Set up the FastAPI application, PostgreSQL, Redis, and Garage as a multi-service Docker Compose stack and prepared it for deployment.
- **Open-source collaboration** — Contributed to Python and backend open-source projects through GitHub issues, pull requests, and code reviews.<br><br>🎯 What I'm Focused On<br><br>Improving my backend architecture skills<br><br>Building practical personal projects<br><br>Learning advanced Python and API patterns<br><br>Contributing to open-source<br><br>🌱 Currently Learning<br><br>FastAPI<br><br>Database optimization<br><br>System design basics<br><br>✨ Personal Traits<br><br>Fast learner<br><br>Problem solver<br><br>Passionate about continuous growth<br><br>Interested in teamwork and real-world challenges


## 🌐 Socials:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/www.linkedin.com/in/arash-hazhir-b18a75326) [![X](https://img.shields.io/badge/X-black.svg?logo=X&logoColor=white)](https://x.com/Arash_hazhir) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:hazhirarash@gmail.com) 

# 💻 Tech Stack:
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi) ![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white) ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
# 📊 GitHub Stats:
![](https://github-readme-stats.vercel.app/api?username=hazhirarash-create&theme=dark&hide_border=false&include_all_commits=true&count_private=true)<br/>
![](https://nirzak-streak-stats.vercel.app/?user=hazhirarash-create&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.vercel.app/api/top-langs/?username=hazhirarash-create&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

## 🏆 GitHub Trophies
![](https://github-profile-trophy.vercel.app/?username=hazhirarash-create&theme=radical&no-frame=false&no-bg=false&margin-w=4)

---
[![](https://visitcount.itsvg.in/api?id=hazhirarash-create&icon=0&color=0)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
