# CLAUDE.md — PlainErrors

This file provides context for AI assistants working on this codebase.

## Project Overview

**PlainErrors** is a Ruby on Rails exception tracking and documentation service. It:

1. Accepts exception reports from external applications via a REST API
2. Displays logged exceptions grouped by name and message in a web UI
3. Allows admins to author **Pages** — curated help content that matches specific exceptions via regex — so users see actionable guidance when their exception is clicked
4. Provides an **embed mode** so third-party sites can surface matched help content inline (and simultaneously log the exception)

The project appears to be Heroku-targeted and was built around 2014.

## Technology Stack

| Layer | Technology |
|---|---|
| Language | Ruby 2.1.5 (`.ruby-version`) |
| Framework | Rails 4.2.0.rc2 |
| Database | PostgreSQL (uses native `~` regex operator) |
| Web server | Puma |
| Admin UI | ActiveAdmin (GitHub edge) + Devise |
| Frontend | Bootstrap 3, Font Awesome 4, jQuery, Turbolinks |
| Asset pipeline | Sass, CoffeeScript, Uglifier |
| Process mgmt | Foreman / Procfile |
| Deployment | Heroku (`rails_12factor`) |

## Directory Structure

```
yeast/
├── app/
│   ├── admin/              # ActiveAdmin resource registrations
│   │   ├── admin_user.rb
│   │   ├── dashboard.rb
│   │   ├── logged_exception.rb
│   │   └── page.rb         # Page form with rubular.com regex helper link
│   ├── assets/
│   │   ├── javascripts/    # application.js, active_admin.js.coffee
│   │   └── stylesheets/    # application.css.scss, active_admin.css.scss
│   ├── controllers/
│   │   ├── application_controller.rb
│   │   ├── logged_exceptions_controller.rb  # Main API + UI controller
│   │   ├── messages_controller.rb           # Exception detail + Page display
│   │   └── embed/
│   │       └── messages_controller.rb       # Embed mode (logs + renders)
│   ├── models/
│   │   ├── admin_user.rb        # Devise-backed admin
│   │   ├── logged_exception.rb  # Exception record; finds matching Page
│   │   └── page.rb              # Help content matched via PostgreSQL regex
│   └── views/
│       ├── layouts/
│       │   ├── application.html.erb  # Bootstrap container layout
│       │   └── embed.html.erb        # Minimal embed layout
│       ├── logged_exceptions/
│       │   ├── index.html.erb  # Exceptions ranked by occurrence count
│       │   └── show.html.erb   # Exception messages grouped by text
│       └── messages/
│           └── show.html.erb   # Exception detail + matched Page body
├── config/
│   ├── routes.rb               # Route definitions (see below)
│   ├── database.yml            # Dev: plain_errors_dev / Test: plain_errors_test
│   ├── secrets.yml
│   └── initializers/
│       ├── active_admin.rb
│       ├── database_connections.rb  # Dynamic pool sizing via DB_POOL env var
│       └── devise.rb
├── db/
│   ├── schema.rb          # Authoritative schema — do not edit directly
│   ├── seeds.rb           # Empty; no seed data defined
│   └── migrate/           # Migration history
├── test/
│   ├── models/            # Stub model tests (currently empty)
│   ├── fixtures/          # YAML fixtures for all three models
│   └── test_helper.rb
├── Gemfile / Gemfile.lock
├── Procfile               # Puma server with configurable threads/workers
└── Rakefile
```

## Database Schema

### `logged_exceptions`
| Column | Type | Notes |
|---|---|---|
| `name` | string | Exception class name, e.g. `NameError` |
| `message` | string | Exception message text |
| `backtrace` | text | Stack trace |
| `created_at/updated_at` | datetime | |

### `pages`
| Column | Type | Notes |
|---|---|---|
| `exception` | string | Exception class to match |
| `message_matcher` | string | PostgreSQL regex pattern |
| `body` | text | Markdown-style help content |
| `created_at/updated_at` | datetime | |

### `admin_users`
Devise-managed; email + encrypted_password, standard Devise columns.

### `active_admin_comments`
Created automatically by ActiveAdmin.

## Routes

```
GET  /                      → logged_exceptions#index   (homepage)
POST /exceptions            → logged_exceptions#create  (API endpoint)
GET  /exceptions            → logged_exceptions#index
GET  /exceptions/:id        → logged_exceptions#show    (grouped by message)
GET  /exceptions/:logged_exception_id/messages/:id
                            → messages#show             (detail + Page)

# Embed namespace (logs exception on access)
GET  /embed/exceptions/:logged_exception_id/messages/:id
                            → embed/messages#show

# ActiveAdmin + Devise
/admin/*                    → ActiveAdmin
/admin_users/sign_in etc.   → Devise
```

**Note:** CSRF verification is disabled on `LoggedExceptionsController` so external apps can POST exceptions without a token.

## Key Domain Logic

### Exception Logging (API)
External apps `POST /exceptions` with params:
```json
{ "exception": { "name": "NameError", "message": "...", "backtrace": "..." } }
```
Returns `200 OK` (no body).

### Page Matching
`Page.matches(name, message)` uses a **PostgreSQL regex operator**:
```sql
WHERE exception = :name AND :message ~ pages.message_matcher
```
This means `message_matcher` must be a valid PostgreSQL regex, not Ruby regex syntax. The admin form links to rubular.com for testing but note the differences between Ruby and PostgreSQL regex flavors.

`LoggedException#page` returns the first matching `Page` (or `nil`).

### Embed Mode
`Embed::MessagesController` inherits from `MessagesController` but overrides `log_exception` to **create** a new `LoggedException` record on every request (rather than looking one up). This means accessing an embed URL both logs the exception and displays help content simultaneously.

## Development Setup

### Prerequisites
- Ruby 2.1.5 (use rbenv or rvm)
- PostgreSQL running locally
- Bundler

### First-time setup
```bash
bundle install
createdb plain_errors_dev
createdb plain_errors_test
bundle exec rake db:schema:load
bundle exec rake db:seed   # no-op currently
```

The default dev database user is `chris` (see `config/database.yml`). Update this for your local user or set `DATABASE_URL`.

### Running the server
```bash
# Using Foreman (reads Procfile):
bundle exec foreman start

# Or directly:
bundle exec puma -t 8:12 -w 2 -p 3000 -e development
```

### Environment variables
| Variable | Default | Purpose |
|---|---|---|
| `PORT` | — | Puma listen port (required by Procfile) |
| `RACK_ENV` | `development` | Rails environment |
| `DB_POOL` | `5` | DB connection pool size |
| `MAX_THREADS` | `5` | Fallback for DB pool size |
| `PUMA_MIN_THREADS` | `8` | Puma min threads |
| `PUMA_MAX_THREADS` | `12` | Puma max threads |
| `PUMA_WORKERS` | `2` | Puma worker processes |

## Running Tests

```bash
bundle exec rake test
# or individual files:
bundle exec ruby -Itest test/models/page_test.rb
```

Tests use Rails' built-in `ActiveSupport::TestCase` with minitest. Fixtures are in `test/fixtures/`. The test suite is mostly empty stubs — tests need to be written.

## Admin Interface

ActiveAdmin is available at `/admin`. Default credentials are set via Devise; create an admin user via:
```bash
bundle exec rails console
AdminUser.create!(email: 'admin@example.com', password: 'password')
```

Pages are managed in the admin panel. The form includes a link to rubular.com pre-populated with the current `message_matcher` pattern to aid regex testing.

## Code Conventions

- **Ruby style**: Standard Rails conventions. No linter config is present.
- **Models**: Thin models; logic is limited to `Page.matches` and `LoggedException#page`.
- **Controllers**: Keep controllers thin. The embed controller inherits from the main controller and overrides one private method.
- **Views**: ERB templates, Bootstrap 3 classes, no custom component abstractions.
- **Migrations**: Never edit `schema.rb` directly. Generate migrations with `rails generate migration`.
- **Strong parameters**: All controllers that accept user input use `permit` (see `exception_params` in `LoggedExceptionsController`).

## Important Gotchas

1. **PostgreSQL regex in `Pages#message_matcher`**: Patterns use PostgreSQL's `~` operator, not Ruby's `Regexp`. Syntax is similar but not identical — use rubular.com with care, or test in `psql` directly.
2. **CSRF disabled on `LoggedExceptionsController`**: This is intentional for the external API. Do not re-enable it or the POST endpoint will break for external clients.
3. **Embed controller creates records on every GET**: Every request to `/embed/exceptions/:name/messages/:message` creates a `LoggedException` row. This is by design to passively collect data, but avoid hitting it in tests without cleanup.
4. **`inherited_resources` from a fork**: The Gemfile references a GitHub fork (`codecraft63/inherited_resources`). If it becomes unavailable, the build will break.
5. **Rails 4.2 RC**: This is a release candidate, not a stable release. Some behavior may differ from the Rails 4.2 stable release.
6. **No production database config**: `config/database.yml` has no `production:` section. Production relies on the `DATABASE_URL` environment variable (standard Heroku pattern).
