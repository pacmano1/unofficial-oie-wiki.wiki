# Data Types and Formats

Data types control how OIE interprets incoming data and produces outgoing data. On the inbound side, the data type **serializes** raw content into an internal representation (typically XML) that filters and transformers can work with. On the outbound side, it **deserializes** the modified internal representation back into a concrete output format. This two-step process is what enables OIE to convert between entirely different message formats within a single channel.

---

## How Data Types Work

The properties available for a given data type depend on two factors: whether it is being used as inbound or outbound, and whether it is attached to a source connector, a destination connector, or a destination's response. The property groups that may appear are:

### Inbound Properties

- **Serialization Properties** — Configure how raw data is converted into the internal format. Some data types (like DICOM and JSON) handle this automatically and have no serialization settings. The Raw data type skips serialization entirely.
- **Batch Properties** — Define how to divide a single inbound payload into multiple messages. Only relevant when Process Batch is turned on in the source settings, and not every data type supports batching.
- **Response Generation Properties** — Control how automatic responses (such as HL7 ACKs) are constructed. These only appear for source connectors when auto-generation is selected in the response settings.
- **Response Validation Properties** — Define how to evaluate responses returned by external systems. Only visible for destination connectors with response validation turned on.

### Outbound Properties

- **Deserialization Properties** — Configure how data is converted from the internal format back into the target output format. Some data types (DICOM, EDI/X12, JSON) need no configuration here, and Raw performs no conversion at all.
- **Template Serialization** — When an outbound template is defined for a transformer, these settings control how that template gets parsed into the internal format.

---

## Supported Data Types

| Data Type | Description |
|---|---|
| **Delimited Text** | Handles CSV, TSV, fixed-width, and other custom-delimited formats with configurable separators |
| **DICOM** | For medical imaging data. Automatically handles conversion between binary DICOM and an XML representation. No serialization settings to configure. |
| **EDI / X12** | Supports UN/EDIFACT, ASC X12, and similar formats built around segment, element, and subelement delimiters |
| **HL7 v2.x** | The standard pipe-delimited HL7 Version 2 format. Offers strict and non-strict parsing, auto-generated ACKs, response validation, and MSH-based batch splitting. |
| **HL7 v3.x** | XML-based HL7 Version 3. Since the wire format is already XML, no serialization/deserialization conversion is needed. Includes an option to remove namespace declarations. |
| **JSON** | JavaScript Object Notation. The `msg` and `tmp` variables become native JavaScript objects instead of E4X XML. No serialization configuration required. |
| **NCPDP** | Pharmacy data in the National Council for Prescription Drug Programs format. Uses configurable field, group, and segment delimiters. |
| **Raw** | A pass-through data type for arbitrary content. The `msg` and `tmp` variables are plain Java Strings. No conversion is performed in either direction. |
| **XML** | Generic XML. Like HL7 v3.x, the wire format matches the internal representation, so no conversion is needed. Has a namespace-stripping option. |

Additional data types are available as commercial extensions (e.g., ASTM E1394).

---

## Internal Representation

Different data types use different object types internally:

- **HL7 v2.x, HL7 v3.x, XML, EDI/X12, NCPDP, Delimited Text, DICOM** — The `msg` and `tmp` variables are E4X XML objects. You access fields using bracket notation like `msg['MSH']['MSH.9']['MSH.9.1']`.
- **JSON** — The variables are standard JavaScript objects. Field access uses standard dot or bracket notation.
- **Raw** — The variables are Java Strings. You work with them using string operations.

---

## Setting Data Types

Each connector has separate inbound and outbound data type settings, accessible through the **Set Data Types** window on the channel's Summary tab.

To perform cross-format transformations, assign different inbound and outbound types. For example:
- **Source inbound**: HL7 v2.x (received from a clinical system)
- **Source outbound**: XML (intermediate format)
- **Destination inbound**: XML
- **Destination outbound**: JSON (delivered to a REST API)

The engine handles all format conversions automatically at each boundary.

---

## Data Type Properties

### HL7 v2.x Properties

**Serialization / Template Serialization / Deserialization:**

| Property | Default | Description |
|---|---|---|
| Parse Field Repetitions | Enabled | Handle field repetitions (non-strict parser only) |
| Parse Subcomponents | Enabled | Handle subcomponents (non-strict parser only) |
| Use Strict Parser | Disabled | Use the HL7 specification-based parser instead of the simplified non-strict parser |
| Validate in Strict Parser | Disabled | Enforce HL7 specification rules during parsing (strict parser only) |
| Strip Namespaces | Enabled | Remove namespace declarations from the XML output (strict parser only) |
| Segment Delimiter | `\r` | Character(s) expected between segments in the raw message |
| Convert Line Breaks | Enabled | Normalize all line break styles (CRLF, CR, LF) to the configured segment delimiter |

**Response Generation:**

| Property | Default | Description |
|---|---|---|
| Successful ACK Code | AA | Code placed in the ACK when processing succeeds |
| Error ACK Code | AE | Code placed in the ACK when an error occurs |
| Rejected ACK Code | AR | Code placed in the ACK when the message is filtered |
| Date Format | yyyyMMddHHmmss.SSS | Format string for timestamps in generated ACKs |
| MSH-15 ACK Accept | Disabled | Consult MSH-15 to decide whether/when to acknowledge |

**Response Validation:**

| Property | Default | Description |
|---|---|---|
| Successful ACK Codes | AA,CA | Codes in a response that indicate acceptance (message marked SENT) |
| Error ACK Codes | AE,CE | Codes that indicate an error on the receiving end (message marked ERROR) |
| Rejected ACK Codes | AR,CR | Codes that indicate rejection (message marked ERROR) |
| Validate Message Control Id | Enabled | Confirm that MSA-2 in the response matches the original message control ID |

### Delimited Text Properties

**Serialization / Template Serialization / Deserialization:**

| Property | Default | Description |
|---|---|---|
| Column Delimiter | `,` | Separator between columns |
| Record Delimiter | `\n` | Separator between records |
| Column Widths | | Comma-separated fixed widths (leave blank for delimiter-based parsing) |
| Quote Token | `"` | Character(s) used to wrap column values that contain special characters |
| Escape Token | `\` | Character(s) used to escape quote tokens within quoted values |
| Column Names | | Comma-separated custom names (defaults to column1, column2, etc.) |

### EDI / X12 Properties

**Serialization / Template Serialization / Deserialization:**

| Property | Default | Description |
|---|---|---|
| Segment Delimiter | `~` | Separator between segments |
| Element Delimiter | `*` | Separator between elements |
| Subelement Delimiter | `:` | Separator between subelements |
| Infer X12 Delimiters | Enabled | For X12 messages, detect delimiters from the message itself rather than using the configured values |

### NCPDP Properties

**Serialization / Template Serialization / Deserialization:**

| Property | Default | Description |
|---|---|---|
| Field Delimiter | 0x1C | Separator between fields |
| Group Delimiter | 0x1D | Separator between groups |
| Segment Delimiter | 0x1E | Separator between segments |
| Use Strict Validation | Disabled | Check the message against the NCPDP schema (deserialization only) |

### XML Properties

**Serialization / Template Serialization:**

| Property | Default | Description |
|---|---|---|
| Strip Namespaces | Disabled | Remove namespace declarations from the XML |

### HL7 v3.x Properties

**Serialization / Template Serialization:**

| Property | Default | Description |
|---|---|---|
| Strip Namespaces | Enabled | Remove namespace declarations from the XML |

---

## Batch Processing by Data Type

Each data type offers different methods for splitting inbound data when Process Batch is enabled:

| Data Type | Batch Split Options |
|---|---|
| **Delimited Text** | Record, Delimiter, Grouping Column, JavaScript |
| **EDI / X12** | JavaScript only |
| **HL7 v2.x** | MSH Segment, JavaScript |
| **HL7 v3.x** | JavaScript only |
| **JSON** | JavaScript only |
| **NCPDP** | JavaScript only |
| **Raw** | JavaScript only |
| **XML** | Element Name, Level, XPath Query, JavaScript |

Every data type supports a **JavaScript batch script** option. Within the script, you have access to a `reader` variable — a Java BufferedReader connected to the inbound data stream. Your script reads from it and returns a String for each message. Return null or an empty string to signal that no more messages remain.

[Back to Home](Home)
