# Database Support

OIE ships with an embedded Apache Derby database by default. Derby works for trying things out, but you should switch to an external database for any production use.

---

## Supported Databases

- **Apache Derby** (embedded, default)
- **PostgreSQL**
- **MySQL**
- **Oracle**
- **SQL Server** (via jTDS or Microsoft driver)

---

## Changing the Database

Database settings live in `conf/mirth.properties`. The key properties are:

- `database` - The database type (`derby`, `postgres`, `mysql`, `oracle`, `sqlserver`)
- `database.url` - JDBC connection URL
- `database.username` / `database.password` - Credentials (not needed for Derby)
- `database.driver` - Override the default JDBC driver class if needed

The properties file contains commented-out examples for each supported database. Uncomment and edit the ones you need.

---

## Connection Pool Settings

The properties file also includes settings for connection pool sizing:

- `database.max-connections` - Max connections for read/write operations (default: 20)
- `database-readonly.max-connections` - Max connections for read-only operations (default: 20)

A read-write split option (`database.enable-read-write-split`) lets you separate read-only queries onto their own connection pool. You can optionally point that pool at a different host (e.g., a read replica) using the `database-readonly.*` properties.

---

## Startup Retry

If the database is unavailable when the server starts, OIE can retry the connection. This is controlled by:

- `database.connection.maxretry` - Number of retry attempts (default: 2)
- `database.connection.retrywaitinmilliseconds` - Wait between retries in ms (default: 10000)

---

## Database Drivers for Connectors

The file `conf/dbdrivers.xml` defines the database drivers available in the **Database Reader** and **Database Writer** connectors. These are separate from the server's own database connection — they control which databases your channels can connect to.

---

## Schema and Migration

OIE creates and updates its database schema automatically on startup. After an upgrade, check **Settings > Database Tasks** in the Administrator for any pending migration tasks that may need to run.

[Back to Home](Home)
