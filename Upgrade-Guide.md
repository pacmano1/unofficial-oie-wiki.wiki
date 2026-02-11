# Upgrade Guide

This guide covers how to upgrade your OIE installation to a newer version.

---

## Before You Upgrade

### 1. Back Up Everything

Before upgrading, create backups of:

- **Server configuration**: Export via the Administrator (**Settings > Server Tab > Server Tasks > Backup Config**) or via the CLI (`exportcfg "path"`). The server configuration includes channels, code templates, alerts, global scripts, and server properties.

  > **Warning:** The Server Configuration file does **not** include user accounts, events, or message/attachment data. Back those up separately if needed.

- **Database**: If using the embedded Derby database, back up the `appdata/mirthdb` folder. If using an external database (PostgreSQL, MySQL, Oracle, SQL Server), create a backup using your database administration tool.
- **Application data directory** (`appdata/`): Contains keystore, embedded database, and configuration map
- **Configuration files** (`conf/`): Especially `mirth.properties` and any customized files
- **Custom database driver entries**: If you have added entries to `conf/dbdrivers.xml`, back up that file
- **JVM parameters**: If you have modified heap size or other JVM settings, back up all `*.vmoptions` files in the installation directory
- **CLI configuration**: If you have customized `conf/mirth-cli-config.properties`, back up that file
- **Custom libraries** (`custom-lib/`): Any user-provided JARs

### 2. Review Release Notes

Check the [Releases page](https://github.com/OpenIntegrationEngine/engine/releases) for:
- Breaking changes
- New features
- Deprecated features
- Database migration notes
- Java version requirements

> **Note:** If you are upgrading through multiple versions (e.g., from 3.x to 4.x), review the release notes for **all** intermediate versions you are skipping. Each version may introduce changes that affect your installation.

### 3. Plan Downtime

Upgrading requires stopping the server. Plan a maintenance window during low-traffic periods.

### 4. Test in a Non-Production Environment

If possible, test the upgrade in a staging environment first:
1. Restore your production backup to a test instance
2. Perform the upgrade
3. Verify channels start and process correctly
4. Test critical workflows end-to-end

---

## Upgrade Process

### Using the Installer

The platform installer supports in-place upgrades:

1. Exit and stop the **Administrator**, **Server Manager**, and **server service/daemon** before proceeding
2. Run the new version installer, choosing the update option
3. Point it to the existing installation directory
4. The installer preserves your `appdata/`, `conf/`, `custom-lib/`, and other user data
5. Restore any custom changes you made to `*.vmoptions` files and `conf/mirth-cli-config.properties` (the installer may overwrite these with new defaults)
6. Start the server
7. The server automatically runs any required database schema migrations on startup

### Using Pre-Packaged Distributions

For archive-based installations (ZIP/TAR.GZ):

1. Exit and stop the **Administrator**, **Server Manager**, and **server service/daemon**
2. Back up the entire installation directory
3. Extract the new version to a temporary location
4. Copy your existing `conf/mirth.properties` to the new installation
5. Copy your `appdata/` directory to the new installation
6. Copy any `custom-lib/` files
7. Copy any custom extensions from `extensions/`
8. Restore custom changes to `conf/dbdrivers.xml`, `*.vmoptions`, and `conf/mirth-cli-config.properties` as needed
9. Start the server from the new installation directory

### Using Docker

Update the image tag in your Docker configuration:

```bash
docker pull openintegrationengine/oie-server:<new-version>
```

Ensure your data volumes are preserved across container updates.

---

## After the Upgrade

### 1. Verify Server Startup

Check the server logs (`logs/mirth.log`) for:
- Successful startup messages
- Database migration completion
- Extension loading
- Any errors or warnings

### 2. Check Database Tasks

Navigate to **Settings > Database Tasks** in the Administrator. Some upgrades create cleanup or optimization tasks for the underlying database. If no tasks appear, the database is up to date.

- These tasks are **not** run automatically — you must select a task row and click **Run Task** in the Database Tasks Tasks panel
- Some tasks require affected channels to be **stopped** before they can execute
- Tasks may take a long time on large databases; monitor progress via the Status column and server logs

### 3. Verify Channels

1. Check that all channels are in their expected state (deployed/undeployed)
2. Start channels and verify message processing
3. Check the Message Browser for any errors
4. Test critical interfaces end-to-end

### 4. Verify Extensions

Check **Extensions** in the Administrator to ensure all plugins and connectors loaded correctly. Custom extensions may not work after an upgrade; check the server log for errors and install updated versions if needed.

---

## Rollback Plan

If the upgrade fails:

1. Stop the server
2. Restore from your backup:
   - Replace the installation directory with the backup
   - Restore the database from backup (if using an external database) or restore the `appdata/mirthdb` folder (if using embedded Derby)
   - Restore `conf/mirth.properties` and any other customized configuration files
3. Start the old version

You can also restore a server configuration backup via the Administrator (**Settings > Server Tab > Server Tasks > Restore Config**). Note that this overwrites all current channels, alerts, server properties, and plugin properties. A confirmation dialog gives you the option to automatically deploy all channels after the restore.

> **Important:** If database migrations have already run, you must restore the database to its pre-upgrade state. You cannot simply run the old version against a migrated database.

---

## Common Upgrade Issues

### Java Version Mismatch
Newer OIE versions may require a newer Java version. Check the release notes for the minimum Java requirement and update Java before upgrading.

### Extension Compatibility
Custom or third-party extensions may not be compatible with the new version. Check with extension providers for updated versions.

### Configuration Changes
New versions may introduce new configuration properties or change defaults. Compare the new `mirth.properties` template with your existing file and merge any new properties. Also check for changes to `dbdrivers.xml`, `log4j2.properties`, and `*.vmoptions` files.

### Large Database Migrations
Some version upgrades include significant database schema changes. These migrations can take a long time on large databases. Plan accordingly and monitor the `logs/mirth.log` for progress.

---

## Version-Specific Notes

Check the [GitHub Releases](https://github.com/OpenIntegrationEngine/engine/releases) page for version-specific upgrade instructions, known issues, and migration notes.

[Back to Home](Home)
