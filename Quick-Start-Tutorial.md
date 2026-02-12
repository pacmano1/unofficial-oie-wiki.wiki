# Quick Start Tutorial

This tutorial walks you through creating your first channel to receive, transform, and route an HL7 message.

---

## Prerequisites

- OIE Server is installed and running (see [Installation Guide](Installation-Guide))
- A compatible Administrator launcher is installed (such as [Ballista](https://github.com/OpenIntegrationEngine/ballista) or the NextGen™ Connect Administrator Launcher)

---

## Step 1: Log In

1. Launch the Administrator client
2. The **Server** field is pre-filled with the server address (default: `https://localhost:8443`). Change it if your server uses a different address or port.
3. Log in with your credentials (default: `admin` / `admin`)
4. On first login, you will be prompted to set up your user account, including choosing a new password and entering your personal information

---

## Step 2: Create a New Channel

1. In the left-hand navigation panel, click **Channels** to open the Channels view
2. In the **Channel Tasks** panel on the left, click **New Channel**
3. Fill in the **Summary** tab:
   - **Name:** `My First Channel`
   - **Description:** `Receives HL7 messages and writes to file`
   - **Data Types:** Leave as default (HL7 v2.x)
4. Navigate to the **Source** tab

---

## Step 3: Configure the Source Connector

The source connector defines how messages enter the channel.

1. Select the **Source** tab
2. Set **Connector Type** to **TCP Listener**
3. Configure:
   - **Local Address:** Select **All interfaces** (listens on `0.0.0.0`)
   - **Local Port:** `6661`
   - **Transmission Mode:** MLLP (default for HL7)
4. The source will now listen for incoming HL7 messages on port 6661

---

## Step 4: Configure a Destination Connector

Destinations define where processed messages are sent.

1. Select the **Destinations** tab
2. The default destination `Destination 1` is already created
3. Set **Connector Type** to **File Writer**
4. Configure:
   - **Directory:** `/tmp/oie-output` (or a Windows path like `C:\oie-output`)
   - **File Name:** `${message.messageId}.hl7`
   - **Template:** `${message.encodedData}` (writes the transformed message)

---

## Step 5: Add a Simple Transformer (Optional)

1. On the **Destinations** tab, click **Edit Transformer**
2. Add a new **Mapper** step:
   - **Variable:** `patientName`
   - **Mapping:** `msg['PID']['PID.5']['PID.5.1'].toString()` (extracts patient last name)
3. Add a **Message Builder** step to modify a field if desired

---

## Step 6: Deploy and Test

1. Click **Save** (Ctrl+S) to save the channel. You will be returned to the Channels view.
2. Select your channel in the channel list
3. In the **Channel Tasks** panel, click **Deploy Channel**
4. You will be taken to the Dashboard, where the channel status should show as **Started** (green)

### Send a Test Message

You can send a test HL7 message using a TCP client such as [HAPI Test Panel](https://hapifhir.github.io/hapi-hl7v2/hapi-testpanel/) or [HL7Spy](https://hl7spy.ca/), or use the built-in **Send Message** dialog:

1. On the **Dashboard**, select your channel in the table
2. In the **Dashboard Tasks** panel on the left, click **Send Message**
3. Paste a sample HL7 message into the text area (or click **Open Text File** to load one from disk):

```
MSH|^~\&|SENDING|FACILITY|RECEIVING|FACILITY|20240101120000||ADT^A01|MSG00001|P|2.3
EVN|A01|20240101120000
PID|1||12345^^^MRN||DOE^JOHN||19800101|M
PV1|1|I|ICU^101^A
```

4. Verify the destinations listed below the message are checked
5. Click **Process Message**
6. Check your output directory for the written file

---

## Step 7: Monitor Results

1. On the **Dashboard**, view message statistics (Received, Filtered, Queued, Sent, Errored) for your channel
2. To inspect individual messages, select the channel and click **View Messages** in the Dashboard Tasks panel (or double-click the channel row) to open the **Message Browser**
3. In the Message Browser, view the raw content, transformed content, encoded data, and any errors for each message

---

## Next Steps

- Learn about [Channels and Connectors](Channels-and-Connectors) in depth
- Explore all available [Connectors](Connector-Reference)
- Set up [Filters and Transformers](Filters-and-Transformers) for advanced routing
- Read the [JavaScript Scripting Reference](JavaScript-Scripting-Reference) for custom logic

[Back to Home](Home)
