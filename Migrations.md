# Migrations

_Work in progress_

Migrations apply changes to the Postgre schema and data, MongoDB, and filesystem outside the normal operation of the application backend.

We use the `virtool migrate` command to create and apply migrations.

Migrations that affect the PostgreSQL schema must be made using the `alembic revision` command. Alembic migrations are applied alongside other migrations with `virtool migrate`.