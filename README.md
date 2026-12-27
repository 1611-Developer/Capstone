# Created.Software

A project portfolio platform built for my M.S. in Software Development capstone at Grand Canyon University. Created.Software gives developers a place to organize their projects, add repository and video links, and present their work through a profile page.

## Features

- Account registration and password-based sign-in.
- A personal dashboard for managing projects.
- Create, edit, and delete projects with names, descriptions, repository links, and optional video links.
- Profile pages at `/profile/:username` that list a user's projects.
- Project ownership checks for viewing and changing project records.

## Technology

| Layer | Tools |
| --- | --- |
| Language | Ruby 3.4.4 |
| Framework | Ruby on Rails 8.0 |
| Database | PostgreSQL |
| Frontend | ERB, Turbo, Stimulus, import maps, Propshaft |
| Authentication | Rails authentication components and bcrypt |
| Testing | Minitest, Capybara, Selenium |
| Deployment tooling | Docker and Kamal |

## Run locally

Install the Ruby version in `.ruby-version`, Bundler, and PostgreSQL with its development libraries. Start PostgreSQL and make sure your local database role can create databases.

```sh
git clone https://github.com/xander-commander/Capstone.git
cd Capstone
bin/setup --skip-server
bin/dev
```

Open <http://localhost:3000> and create an account at `/signup`.

`bin/setup` installs gems and prepares the database. Development uses `capstone_development`; tests use the separate `capstone_test` database. Adjust `config/database.yml` for your local PostgreSQL connection, or set `DATABASE_URL` for the environment you are running.

The seed file does not create sample users or projects.

## Main routes

| Route | Purpose |
| --- | --- |
| `/` | Home page |
| `/signup` | Create an account |
| `/login` | Sign in |
| `/dashboard` | Manage your portfolio |
| `/projects` | Project management |
| `/profile/:username` | View a user's profile and projects |

## Checks

With PostgreSQL running and a separate test database configured:

```sh
bin/rails db:test:prepare
bin/rails test
bin/rails test:system
bin/rubocop
bin/brakeman --no-pager
bin/importmap audit
```

System tests require a Selenium-compatible browser and driver. The repository includes a GitHub Actions workflow for tests, style checks, and security scans.

## Project structure

- `app/controllers/` — authentication, profiles, dashboards, and project actions.
- `app/models/` — users, sessions, and projects.
- `app/views/` — portfolio pages and account forms.
- `db/` — schema and migrations.
- `test/` — model and controller tests.
- `config/` — routes, database connections, and environment settings.

## Deployment

The repository includes a production Dockerfile and Kamal configuration. Configure the target host, database connections, Rails credentials, and storage before deploying. Production defines primary, cache, queue, and cable databases in `config/database.yml`; configure their connections for your hosting environment.

Provide `RAILS_MASTER_KEY` when encrypted credentials are needed. Database configuration supports `DATABASE_URL` and `CAPSTONE_DATABASE_PASSWORD`. Keep secret values outside source control.
