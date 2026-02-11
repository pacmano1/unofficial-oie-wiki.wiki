# Alerts and Notifications

OIE includes a built-in, error-driven alerting system that watches for problems on selected channels and takes action when they occur — typically sending an email or routing data to another channel. The **Advanced Alerting** commercial extension builds on this with metric-based triggers, escalation tiers, scheduling, and notification throttling.

This page covers the built-in alerting capabilities.

---

## How Alerts Work

An alert is a background process that watches for specific categories of errors on the channels and connectors you choose. When a matching error occurs, the alert fires all of its configured actions — sending emails, notifying users, or dispatching a message to a designated channel.

The **Alerts** view in the main navigation shows a summary table of all configured alerts:

| Column | Description |
|---|---|
| **Status** | Whether the alert is currently enabled or disabled |
| **Name** | The alert name |
| **Id** | The alert's unique identifier |
| **Alerted** | How many times the alert has fired since it was last enabled |

---

## Creating and Editing an Alert

Click **New Alert** in the Alerts task panel, or select an existing alert and click **Edit Alert** (you can also double-click an alert row). The Edit Alert view has three main configuration areas: error types, channel selection, and actions.

### Error Types and Regex

Choose which categories of error should trigger the alert. You can select one or more from the following list:

| Error Category | What It Covers |
|---|---|
| **Any** | All error categories at once |
| **Source Connector** | Errors during source connector startup, message receipt, or response delivery |
| **Destination Connector** | Errors during destination connector startup, message dispatch, or response receipt |
| **Serializer** | Errors when converting a message to or from its internal representation (e.g. parsing HL7 to XML) |
| **Filter** | Errors thrown by a source or destination filter rule |
| **Transformer** | Errors thrown by a source or destination transformer step |
| **User Defined Transformer** | Errors triggered by a manual call to `alerts.sendAlert` from any script |
| **Response Validation** | Errors from destination response validation — for example, receiving an HL7 NACK |
| **Response Transformer** | Errors from a destination's response transformer step |
| **Attachment Handler** | Errors from the attachment handler |
| **Deploy Script** | Errors from a channel's deploy script |
| **Preprocessor Script** | Errors from a global or channel preprocessor script |
| **Post Processor Script** | Errors from a global or channel post processor script |
| **Undeploy Script** | Errors from a channel's undeploy script |

You can optionally provide a **regex pattern** that is matched against the error source, message text, and exception stack trace. Only errors that match the regex will trigger the alert.

### Channel and Connector Selection

The channel tree lets you pick exactly which channels and connectors the alert should monitor. You can enable or disable individual connectors within a channel — for example, watching only the source connector and ignoring destinations.

Two special entries are available:

- **[New Channels]** — Automatically include any channel created after the alert was set up
- **[New Destinations]** — Automatically include any new destination added to an already-monitored channel

Use the **Filter** field above the tree to search channels by name, and the **Enable** / **Disable** buttons to toggle selection in bulk.

### Actions

Each alert can have multiple actions that all fire when the alert triggers. For every action, you choose a **protocol** and a **recipient**:

| Protocol | Behavior |
|---|---|
| **Email** | Sends an email to the address specified in the Recipient column. Uses the Subject and Template fields. |
| **User** | Sends an email to the email address on file for the selected OIE user account |
| **Channel** | Dispatches the Template content as a message to the channel specified in the Recipient column. The Subject field is ignored. |
| **Role** | Sends an email to every user assigned to the selected role (only available when the User Authorization extension is installed) |

#### Subject and Template

The **Subject** line (used only for email-based protocols) and the **Template** body both support alert variables and Velocity replacement syntax. You can also reference any Global Map or Configuration Map entry.

---

## Alert Variables

These variables can be used in the Subject and Template fields:

| Variable | Description |
|---|---|
| `${alertId}` | The alert's unique ID |
| `${alertName}` | The alert's name |
| `${serverId}` | The server's unique ID |
| `${globalMapVariable}` | Placeholder indicating any global or configuration map variable can be used |
| `${date}` | The current date in human-readable format |
| `${systemTime}` | The current time as a Unix epoch value in milliseconds |
| `${error}` | The full error output including source location, line number, and details |
| `${errorMessage}` | The exception message or detail string, when an exception is involved |
| `${errorType}` | The error category (matches the categories listed above) |
| `${channelId}` | The ID of the channel where the error occurred |
| `${channelName}` | The name of that channel |
| `${connectorName}` | The name of the connector where the error occurred |
| `${connectorType}` | Whether the connector is a source or destination |
| `${messageId}` | The message ID associated with the error |

### Example Template

```
Channel: ${channelName} (${channelId})
Connector: ${connectorName}
Message ID: ${messageId}
Date: ${date}

${error}
```

---

## Email Configuration

For email-based alert actions to work, you need to configure the SMTP settings on the **Server** tab under **Settings**:

| Setting | Description |
|---|---|
| **SMTP Host** | Your mail server hostname |
| **SMTP Port** | The mail server port |
| **Send Timeout** | How long to wait before giving up on a connection (in milliseconds) |
| **Default From Address** | The sender address for outgoing alert emails |
| **Secure Connection** | None, STARTTLS, or SSL |
| **Require Authentication** | Whether the mail server requires a username and password |
| **Username / Password** | SMTP credentials (when authentication is enabled) |

You can test the configuration with the **Send Test Email** button.

> **Note:** When saving an alert that uses email actions, OIE will warn you if SMTP settings have not been configured.

---

## Managing Alerts

### Alert Tasks

| Task | Description |
|---|---|
| **Refresh** | Reload the alerts table |
| **New Alert** | Create a new alert and open the editor |
| **Import Alert** | Load an alert from an XML file |
| **Export All Alerts** | Save all alerts as individual XML files |
| **Export Alert** | Save the selected alert as an XML file |
| **Delete Alert** | Permanently remove the selected alert |
| **Edit Alert** | Open the selected alert in the editor |
| **Enable Alert** | Activate the alert so it begins monitoring |
| **Disable Alert** | Deactivate the alert without deleting it |

### Edit Alert Tasks

While editing an alert, two additional tasks are available:

- **Save Alert** — Commits your changes. If the alert is enabled, it immediately begins watching for matching errors.
- **Export Alert** — Saves the current alert to an XML file.

[Back to Home](Home)
