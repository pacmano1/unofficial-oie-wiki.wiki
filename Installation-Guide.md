# Installation Guide

## System Requirements

### Minimum Requirements
| Component | Requirement |
|---|---|
| **Java** | JDK 17 or later (Oracle JDK/JRE or OpenJDK distributions) |
| **Processor** | x86 or x86_64 processor |
| **RAM** | 512 MB minimum (1 GB+ recommended) |
| **Disk** | 500 MB for installation; additional for message storage |
| **OS** | Windows, Linux (RPM/DEB), macOS |

### Supported Databases

All database access is JDBC-based.

| Database | Notes |
|---|---|
| **Apache Derby** | Embedded, default for evaluation/development only. **Not recommended for production.** |
| **PostgreSQL** | Production-ready. |
| **MySQL** | Production-ready. |
| **Oracle** | Production-ready. |
| **SQL Server** | Production-ready. |

> **Note:** These version requirements govern only the backing database used by the OIE server itself. Your channels are free to read from and write to any JDBC-accessible database, regardless of type or version.


---

## Installation Methods

### 1. Platform Installers

Pre-built installers are available for each operating system:

| Platform | Format |
|---|---|
| Windows | `.exe` installer |
| Linux | `.sh` |
| macOS | `.dmg` |

Installers are available with or without a bundled JRE. Using an installer with a bundled JRE is the fastest way to get started.

Download the latest release from the [Releases page](https://github.com/OpenIntegrationEngine/engine/releases).

During installation, you will be prompted to select a destination directory.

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
- **Windows**: `.zip`
- **Linux**: `.tar.gz`
- **macOS**: `.tar.gz`

Extract and run directly without a formal installer.

---

## Directory Layout

After installation, the directory structure is:

```
OIE_HOME/
├── appdata/              # Application data directory
│   ├── mirthdb/          # Embedded Derby database (if using Derby)
│   ├── keystore.jks      # TLS keystore
│   └── configuration.properties  # Configuration map
├── cli-lib/              # CLI libraries
├── client-lib/           # Administrator client libraries
├── conf/                 # Configuration files
│   ├── mirth.properties          # Main server configuration
│   ├── dbdrivers.xml             # Database driver definitions
│   ├── log4j2.properties         # Logging configuration
│   └── mirth-cli-config.properties  # CLI defaults
├── custom-lib/           # User-provided libraries (added to server classpath)
├── docs/                 # Documentation and license info
│   └── javadocs/         # API javadocs
├── extensions/           # Plugins and connector extensions
├── logs/                 # Server log files
├── manager-lib/          # Server Manager libraries
├── public_html/          # Web server root
├── server-lib/           # Server libraries
├── webapps/              # Web applications
├── oieserver              # Server launcher script (Linux/macOS)
├── oieserver.ps1          # Server launcher script (Windows PowerShell)
└── oieserver.vmoptions    # JVM options for the server
```

---

## Post-Installation Setup

### 1. Start the Server

OIE is installed as a native service on each platform:

**Windows:**
```
net start "OIE Server"
```
Or use the Windows Services console (`services.msc`).

**Linux:**
```bash
sudo systemctl start oieserver
```

**macOS:**
```bash
sudo launchctl load /Library/LaunchDaemons/com.oie.server.plist
```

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

1. Install a compatible Administrator launcher (Ballista, Nextgen, or Bridgelink). **Note:** IcedTea and OpenWebStart are not compatible and will not work.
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
