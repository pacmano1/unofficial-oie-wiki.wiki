# Plugins and Extensions

OIE has a modular architecture where most features are implemented as extensions. Extensions include connectors, data types, plugins, and transmission mode providers.

---

## Installed Extensions

The following extensions ship with OIE:

### Connectors
| Extension | Description |
|---|---|
| `dicom` | DICOM Listener and Sender |
| `doc` | Document Writer (PDF/RTF) |
| `file` | File/FTP/SFTP/S3/SMB/WebDAV Reader and Writer |
| `http` | HTTP Listener and Sender |
| `jdbc` | Database Reader and Writer |
| `jms` | JMS Listener and Sender |
| `js` | JavaScript Reader and Writer |
| `smtp` | SMTP Email Sender |
| `tcp` | TCP Listener and Sender |
| `vm` | Channel Reader and Writer (internal routing) |
| `ws` | Web Service (SOAP) Listener and Sender |

### Data Types
| Extension | Format |
|---|---|
| `datatype-delimited` | Delimited text (CSV, TSV, custom) |
| `datatype-dicom` | DICOM |
| `datatype-edi` | EDI / X12 |
| `datatype-hl7v2` | HL7 v2.x |
| `datatype-hl7v3` | HL7 v3.x / CDA |
| `datatype-json` | JSON |
| `datatype-ncpdp` | NCPDP |
| `datatype-raw` | Raw (unstructured) |
| `datatype-xml` | XML |

### Plugins
| Extension | Description |
|---|---|
| `dashboardstatus` | Connector-level status monitoring on the Dashboard |
| `datapruner` | Automated message data pruning |
| `destinationsetfilter` | Dynamic destination routing |
| `directoryresource` | File-based custom library resources |
| `globalmapviewer` | View global and channel map variables |
| `httpauth` | HTTP authentication providers (Basic, Digest, JavaScript, Custom Java Class, OAuth 2.0 Token Verification) |
| `serverlog` | Real-time server log viewer in the Administrator |
| `simple-channel-history` | Channel and code template version history tracking |
| `tls-manager` | TLS-enabled connectors and certificate management |
| `rbac` | Role-based access control |

### Viewers
| Extension | Description |
|---|---|
| `dicomviewer` | DICOM image viewer |
| `imageviewer` | General image viewer |
| `pdfviewer` | PDF document viewer |
| `textviewer` | Text content viewer |

### Transmission Modes
| Extension | Description |
|---|---|
| `mllpmode` | MLLP framing for TCP connections |

---

## Extension Directory Structure

Extensions are stored in:
```
OIE_HOME/extensions/
```

Each extension has its own subdirectory. Connectors use `source.xml` and/or `destination.xml` for metadata, while plugins and data types use `plugin.xml`:
```
extensions/
├── http/                         # Connector example
│   ├── http-server.jar           # Server-side classes
│   ├── http-client.jar           # Client-side classes (downloaded to Administrator)
│   ├── http-shared.jar           # Shared classes
│   ├── source.xml                # Source connector metadata
│   └── destination.xml           # Destination connector metadata
└── datapruner/                   # Plugin example
    ├── datapruner-server.jar
    ├── datapruner-client.jar
    ├── datapruner-shared.jar
    └── plugin.xml                # Plugin metadata descriptor
```
Some extensions also include a `lib/` or `libs/` subdirectory for third-party dependencies.

---

## Extension Metadata

Extension metadata descriptors (`plugin.xml` for plugins, `source.xml`/`destination.xml` for connectors) define:
- Extension name, author, and version
- Server-side and client-side class names
- Library JAR paths and types (server, client, shared)
- API provider classes (servlet interfaces and implementations)

---

## Managing Extensions

### In the Administrator
Navigate to **Extensions** in the main menu:
- View all installed extensions in separate Connectors and Plugins tables
- See extension metadata (name, author, version, URL, description)
- Enable or disable extensions

### Enabling/Disabling
1. Select an extension in the list
2. Click **Enable** or **Disable**
3. Restart the server for the change to take effect

---

## Installing New Extensions

In the Administrator, go to **Extensions** and use the **Install Extension from File System** panel. Browse for the extension ZIP file and click **Install**. The server will install it after a restart.

Extensions can also be installed manually:

1. Obtain the extension package (typically a ZIP file)
2. Stop the OIE server
3. Extract the extension into the `extensions/` directory
4. Start the OIE server

---

## Community-Contributed Plugins

The following plugins ship with OIE and were contributed by community vendors.

### Simple Channel History

The [Simple Channel History](https://github.com/pacmano1/simple-channel-history) plugin by Diridium Technologies tracks revision history for channels and code templates. When you save a channel or code template, the plugin automatically stores a snapshot so you can compare versions side-by-side or revert to an earlier revision.

### TLS Manager

The [TLS Manager](https://github.com/NovaMap-Health/tls-manager-plugin) plugin by NovaMap Health provides TLS-enabled networking for connectors and a web-based certificate manager. Access the certificate manager at `https://<host>:8443/tls-manager/`.

---

## Developing Custom Extensions

Custom extensions can be developed by implementing the appropriate extension point interfaces or abstract classes:

| Extension Type | Class/Interface |
|---|---|
| **Server Plugin** | `ServerPlugin` (interface) |
| **Service Plugin** | `ServicePlugin` (interface, extends ServerPlugin) |
| **Channel Plugin** | `ChannelPlugin` (interface, extends ServerPlugin) |
| **Data Type** | `DataTypeServerPlugin` (abstract class) |
| **Resource Plugin** | `ResourcePlugin` (interface, extends ServerPlugin) |
| **Library Plugin** | `LibraryPlugin` (interface, extends ResourcePlugin) |
| **Authorization Plugin** | `AuthorizationPlugin` (interface, extends ServerPlugin) |
| **Transmission Mode** | `TransmissionModeProvider` (abstract class, implements ServerPlugin) |
| **Code Template Plugin** | `CodeTemplateServerPlugin` (interface, extends ServerPlugin) |
| **Multi-Factor Auth Plugin** | `MultiFactorAuthenticationPlugin` (abstract class, extends ServicePlugin) |

Extension development requires:
1. Creating server-side and/or client-side JAR files
2. Writing a metadata descriptor (`plugin.xml` for plugins, `source.xml`/`destination.xml` for connectors)
3. Packaging everything into the extension directory structure
4. Testing with a running OIE instance

[Back to Home](Home)
