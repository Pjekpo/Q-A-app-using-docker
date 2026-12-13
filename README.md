# Q&A Quiz App with Docker

A small quiz application split into two Node.js microservices and a MySQL database, each running in its own Docker container and started together with Docker Compose. Built for a Computer Science module at the University of Central Lancashire to learn containerised microservices.

## Services

| Service | Folder | Port on your machine | What it does |
| --- | --- | --- | --- |
| Question service | `questionapp/` | `4000` | Lets a user pick a category and get a random multiple-choice question, then check their answer. |
| Submit service | `submitapp/` | `4200` | A form for adding new questions (question text, four options, correct answer, category). Includes Swagger API docs. |
| MySQL database | Docker image `mysql` | `4002` | Stores categories and questions. |

## API

**Question service** (`questionapp/Question.js`)

- `GET /categories` returns all category names.
- `GET /question/:category` returns a random question from that category.

**Submit service** (`submitapp/Submit.js`)

- `GET /categories` returns all category names.
- `POST /submit` adds a new question to a category.
- `GET /docs` serves the OpenAPI (Swagger) documentation.

All database queries are parameterised.

## Database

`data.sql` creates the `data` database with two tables:

- `quiz_categories` (`id`, `name`), seeded with *General* and *Science*.
- `quiz_questions` (`id`, `category_id`, `text`, `option_a` to `option_d`, `correct_answer`), with a foreign key to `quiz_categories`.

## Running it

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
git clone https://github.com/Pjekpo/Q-A-app-using-docker.git
cd Q-A-app-using-docker
cp .env.example .env
```

Open `.env` and set your own database passwords, then start everything:

```bash
docker compose up --build
```

Then load the schema and sample data into the database container (first run only; use Git Bash on Windows):

```bash
docker exec -i mysql-db sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < data.sql
```

The passwords live only in `.env`, which is not committed. MySQL sets them the first time the database is created, so if you change them later, run `docker compose down -v` first (this deletes the local database) and start again.

Open:

- Question page: http://localhost:4000/Qcode.html
- Submit page: http://localhost:4200/Scode.html
- API docs: http://localhost:4200/docs

## Tech

Node.js, Express, MySQL 8 (`mysql2`), Swagger (`swagger-jsdoc`, `swagger-ui-express`), HTML, CSS, JavaScript, Docker, Docker Compose.

## Author

Praise Ekpo
