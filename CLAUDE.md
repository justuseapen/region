# CLAUDE.md — Region

## Project Overview

Region is an Elixir/Phoenix web application that provides a location-based document system. Users can create documents ("docs") tied to geographic coordinates (latitude/longitude) and query for documents near a given location. The API is served via GraphQL (Absinthe).

## Tech Stack

- **Language:** Elixir ~> 1.5
- **Framework:** Phoenix ~> 1.4.1
- **Database:** PostgreSQL (via Ecto ~> 3.0 / Postgrex)
- **GraphQL:** Absinthe ~> 1.4.0 with Absinthe.Plug ~> 1.4
- **Frontend:** React (via react_phoenix ~> 1.0.0), bundled with Webpack
- **JSON:** Jason ~> 1.0 (Phoenix default), Poison ~> 2.2.0 (used by Absinthe)

## Repository Structure

```
region/
├── assets/                    # Frontend assets (JS, CSS)
│   ├── js/
│   │   ├── app.js             # Webpack entry point, mounts React app
│   │   └── components/        # React components
│   │       └── DocsIndex.js   # Main docs listing component
│   └── css/                   # Stylesheets
├── config/                    # Environment-specific configuration
│   ├── config.exs             # Base config
│   ├── dev.exs                # Dev config (port 4000, postgres)
│   ├── test.exs               # Test config (port 4002, sandbox pool)
│   └── prod.exs               # Production config
├── lib/
│   ├── region/                # Business logic (contexts & schemas)
│   │   ├── application.ex     # OTP application supervisor
│   │   ├── repo.ex            # Ecto Repo + custom execute_and_load/4
│   │   ├── docs.ex            # Docs context (list_docs, create_doc)
│   │   ├── docs/
│   │   │   ├── doc.ex         # Doc schema (title, body)
│   │   │   └── location.ex    # Location schema (legacy, see location_docs)
│   │   ├── location_docs.ex   # LocationDocs context (geospatial queries)
│   │   └── location_docs/
│   │       └── location_doc.ex # LocationDoc schema (lat, long, doc_id)
│   ├── region.ex              # Application module
│   └── region_web/            # Web layer
│       ├── endpoint.ex        # Phoenix endpoint
│       ├── router.ex          # Routes: /, /api (GraphQL), /graphiql
│       ├── schema.ex          # Absinthe GraphQL schema (queries + mutations)
│       ├── schema/
│       │   └── types.ex       # GraphQL type definitions (:doc, :location_doc)
│       ├── resolvers/
│       │   ├── docs.ex        # Resolver for docs query
│       │   └── location_docs.ex # Resolver for location_docs query + create_doc mutation
│       ├── controllers/
│       │   └── page_controller.ex
│       ├── views/
│       └── templates/
├── priv/
│   └── repo/
│       ├── migrations/        # Ecto migrations
│       └── seeds.exs          # Seed data (sample docs in Baltimore area)
└── test/                      # ExUnit tests
```

## Key Commands

```bash
# Setup
mix deps.get                    # Install Elixir dependencies
cd assets && npm install        # Install JS dependencies
mix ecto.setup                  # Create DB, run migrations, seed data
                                # (alias for: ecto.create, ecto.migrate, seeds)

# Development
mix phx.server                  # Start Phoenix server on localhost:4000

# Database
mix ecto.create                 # Create database
mix ecto.migrate                # Run migrations
mix ecto.reset                  # Drop + recreate + migrate + seed
mix ecto.rollback               # Rollback last migration

# Testing
mix test                        # Run tests (auto-creates DB + migrates)

# Code formatting
mix format                      # Format Elixir code per .formatter.exs
```

## Database Schema

Two primary tables:

- **docs** — `id`, `title` (string), `body` (text), `inserted_at`, `updated_at`
- **location_docs** — `id`, `latitude` (float), `longitude` (float), `doc_id` (FK to docs), `inserted_at`, `updated_at`

A `LocationDoc` belongs to a `Doc`. This represents a document pinned to a geographic location.

## GraphQL API

Endpoint: `POST /api` (also `/graphiql` for the interactive explorer in dev)

### Queries

- `docs` — Returns all docs (`[{id, title, body, created_at}]`)
- `locationDocs(latitude: Float, longitude: Float, sortDirection: String)` — Returns location docs within 1.5 miles of given coordinates. `sortDirection` accepts `"closest"` or `"newest"`.

### Mutations

- `createDoc(title: String!, body: String!, latitude: Float!, longitude: Float!)` — Creates a doc and its associated location_doc.

### Types

- `:doc` — id, title, body, created_at (aliased from inserted_at)
- `:location_doc` — id, latitude, longitude, doc (resolved association)

## Architecture Patterns

### Phoenix Contexts

The app follows Phoenix context conventions with two contexts:

- **`Region.Docs`** — CRUD for documents
- **`Region.LocationDocs`** — CRUD + geospatial queries for location-bound documents

### Custom Repo Function

`Region.Repo.execute_and_load/4` executes raw SQL queries and loads results into Ecto structs. This is used for the geospatial proximity query (Haversine formula) that finds docs within 1.5 miles of a given coordinate. Results are sorted in Elixir after query execution.

### Frontend

The Phoenix app serves a single-page React application. The `index.html.eex` template renders a `<div id="react-app">` container, and `assets/js/app.js` mounts the `DocsIndex` React component into it.

## Configuration

- **Dev database:** `region_dev` on `localhost` (postgres/postgres)
- **Test database:** `region_test` on `localhost` (postgres/postgres, sandbox pool)
- **Dev server port:** 4000
- **Test server port:** 4002
- **Webpack:** Dev mode with watch, entry point at `assets/js/app.js`

## Conventions

- Elixir code follows standard Phoenix conventions and is formatted with `mix format`
- Contexts encapsulate business logic; schemas define data structures
- GraphQL resolvers are thin wrappers that delegate to context functions
- Raw SQL is used for complex geospatial queries (Haversine distance formula)
- React components use class-based syntax
- Database credentials for dev/test are the standard `postgres/postgres` defaults
