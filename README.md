# Ledger

Ledger is a financial planning application that helps users manage their finances by making it easy to track and visualize spending, build budgets, create savings plans, and more! 

## Development

### Prerequisites

You'll need Java 25 and Docker with the Compose plugin. Start Docker before running the app, and run the commands below from the repository root.

If you use [mise](https://mise.jdx.dev/), install Java 25 from [`mise.toml`](mise.toml):

```sh
mise install
```

### Run locally

```sh
./gradlew bootRun
```

`bootRun` starts PostgreSQL 18 through Docker Compose and waits for it to accept connections before launching the app with the `local` profile. The app listens on port `8080` and connects to the `ledger` database at `localhost:5432`. The connection settings are in [`application-local.yml`](src/main/resources/application-local.yml).

PostgreSQL stays running after you stop the app. To stop it and keep its data:

```sh
docker compose stop postgres
```

If the database fails to start, check `docker compose logs postgres` and make sure port `5432` is available.

### Database changes

Add schema changes as versioned SQL files in [`src/main/resources/db/migration/`](src/main/resources/db/migration/). At startup, Flyway applies pending migrations and Hibernate checks that the schema matches the entity mappings.

On a fresh data volume, PostgreSQL runs [`local/db/initialize.sql`](local/db/initialize.sql) to create the `ledger` database and role.

### Development commands

| Command | Purpose |
| --- | --- |
| `./gradlew test` | Run tests. |
| `./gradlew check` | Run tests and ktlint checks. |
| `./gradlew ktlintFormat` | Format Kotlin code. |
| `./gradlew bootJar` | Build the executable JAR in `build/libs/`. |
| `./gradlew startPostgres` | Start the local database without launching the app. |
