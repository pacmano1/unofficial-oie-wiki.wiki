# Installation Guide

## System Requirements

### Minimum Requirements
| Component | Requirement |
|---|---|
| **Java** | JDK 17 or later (OpenJDK distributions such as Zulu, Temurin, etc.) |
| **Processor** | x86_64 or ARM |
| **RAM** | 256 MB default heap (`-Xmx256m`); increase for production workloads |
| **OS** | Windows, Linux, macOS |

### Supported Databases

All database access is JDBC-based.

| Database | Notes |
|---|---|
| **Apache Derby** | Embedded, default for evaluation/development only. **Not recommended for production.** |
| **PostgreSQL** | Production-ready. |
| **MySQL** | Production-ready. |
| **Oracle** | Production-ready. |
| **SQL Server** | Production-ready. Supported via both the Microsoft JDBC driver and jTDS. |
| **SQLite** | Available in `dbdrivers.xml` for channel-level use. |

> **Note:** These version requirements govern only the backing database used by the OIE server itself. Your channels are free to read from and write to any JDBC-accessible database, regardless of type or version.


---

## Installation Methods

### 1. Platform Installers

Pre-built installers are available for each operating system:

| Platform | Format |
|---|---|
| Windows | `.exe` installer (x64 and ARM) |
| Linux | `.sh` installer |
| macOS | macOS application folder (ARM and Intel) |

Installers are available with or without a bundled JRE (Zulu 17). Using an installer with a bundled JRE is the fastest way to get started.

Download the latest release from the [Releases page](https://github.com/OpenIntegrationEngine/engine/releases).

The installer requires administrator privileges and walks you through the following steps:

1. **License Agreement** — review and accept the license
2. **Preview Release Info** — notes about the current release
3. **Installation Directory** — choose where to install
4. **Component Selection** — select which components to install

Default settings from `mirth.properties` are applied automatically; the installer does not prompt for database or port customization. Ports default to 8080 (HTTP) and 8443 (HTTPS). Runtime-created directories (e.g., `appdata/`) are retained across installs.

### 2. Command-Line Installation (Headless)

If you are installing on a server with no graphical display, the `.sh` installer can run entirely in your terminal. A few interactive capabilities (such as browsing for extension zip files) are unavailable in this mode, but all core configuration is supported.

```bash
# Make the installer executable
chmod +x oie-x.x.x-unix.sh

# Run in interactive console mode
sudo ./oie-x.x.x-unix.sh

# Or run in non-interactive mode with all defaults
sudo ./oie-x.x.x-unix.sh -q
```

On macOS or Linux machines that do have a display, you can still force terminal mode by passing `-c` to the `.sh` installer, though in most cases the GUI experience is simpler.

The text-based installer prompts you through the same choices as the graphical version.

### 3. Pre-packaged Distributions

Pre-packaged archives are available:
- **Windows**: `.zip` (x64 and ARM)
- **Linux**: `.tar.gz`

Extract and run directly without a formal installer.

---

## Directory Layout

After installation, the directory structure is:

```
OIE_HOME/
├── appdata/                # Application data directory
│   ├── mirthdb/            # Embedded Derby database (if using Derby)
│   ├── keystore.jks        # TLS keystore
│   ├── extension.properties        # Installed extensions metadata
│   ├── server.id           # Unique server identifier
│   └── configuration.properties    # Configuration map (created at runtime)
├── cli-lib/                # CLI libraries
├── client-lib/             # Administrator client libraries
├── conf/                   # Configuration files
│   ├── mirth.properties            # Main server configuration
│   ├── dbdrivers.xml               # Database driver definitions
│   ├── log4j2.properties           # Logging configuration
│   ├── mirth-cli-config.properties # CLI defaults
│   ├── base_includes.vmoptions     # Base JVM options (do not modify)
│   ├── custom.vmoptions            # Custom user-defined JVM options
│   └── default_modules.vmoptions   # Java 9+ module system options
├── custom-lib/             # User-provided libraries (disabled by default)
├── docs/                   # Documentation and license info
│   └── javadocs/           # API javadocs
├── extensions/             # Plugins and connector extensions
├── logs/                   # Server log files
├── public_html/            # Web server root
├── public_api_html/        # REST API documentation
├── server-launcher-lib/    # Launcher support libraries
├── server-lib/             # Server libraries
├── webapps/                # Web applications
├── mirth-server-launcher.jar   # Server launcher JAR
├── mirth-cli-launcher.jar      # CLI launcher JAR
├── oiecommand              # CLI launcher executable
├── oieserver               # Server launcher (console mode)
├── oieserver.ps1           # Server launcher script (Windows PowerShell)
├── oieservice              # Service launcher (registered as OS service)
├── oieserver.vmoptions     # JVM options for the server (console mode)
└── oieservice.vmoptions    # JVM options for the server (service mode)
```

---

## Post-Installation Setup

### 1. Start the Server

The installer registers a native service that starts automatically on each platform:

**Windows:**
```
net start "Open Integration Engine Service"
```
Or use the Windows Services console (`services.msc`).

**Linux:**
```bash
sudo systemctl start oieservice
```

**macOS:**
The service starts automatically after a reboot. The launchd identifier is `com.oie.oieservice`.

You can also start the server directly from the command line:

**Linux/macOS:**
```bash
./oieserver
```

**Windows (PowerShell):**
```powershell
.\oieserver.ps1
```

### 2. Access the Administrator

1. Install an Administrator launcher such as [Ballista](https://github.com/OpenIntegrationEngine/ballista), or use the built-in JNLP/WebStart mechanism available at `http://localhost:8080`.
2. Launch the Administrator and connect to `https://localhost:8443`
3. Log in with the default credentials:
   - **Username:** `admin`
   - **Password:** `admin`

> **WARNING:** Change the default password immediately after first login.

### 3. Configure the Database

For production environments, switch from the embedded Derby database to a production-grade database. See [Database Support](Database-Support) for details.

---

## Upgrading

The installer supports in-place upgrades from previous versions. Back up your `appdata/` directory and `conf/mirth.properties` before upgrading.

[Back to Home](Home)
