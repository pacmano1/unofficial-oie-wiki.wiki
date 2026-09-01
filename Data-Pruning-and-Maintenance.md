# Data Pruning and Maintenance

OIE stores message data in the database. Without regular maintenance, this data can grow unbounded and impact performance. The Data Pruner automates message cleanup.

---

## Data Pruner

The Data Pruner is a built-in plugin that automatically removes old message data based on configurable retention policies.

### Accessing the Data Pruner
Navigate to **Settings > Data Pruner** in the Administrator.

### Global Settings

| Setting | Description |
|---|---|
| **Enabled** | Enable/disable the data pruner (disabled by default) |
| **Pruning Schedule** | Interval, daily time, or cron expression for when pruning runs |
| **Pruning Block Size** | Number of messages processed per pruning batch (default 1000; range 50 to 10000) |
| **Archiving Enabled** | Enable message archiving before pruning (disabled by default) |
| **Archiver Block Size** | Number of messages per archiver batch (default 50; max 1000) |
| **Include Attachments** | Include message attachments in archives (disabled by default) |
| **Prune Events** | Enable pruning of server events |
| **Max Event Age** | Maximum age of events to retain when event pruning is enabled |

### Per-Channel Pruning

Each channel can have its own pruning settings configured in the channel properties:

| Setting | Description |
|---|---|
| **Prune metadata older than N days** | Remove message metadata after this many days |
| **Prune content older than N days** | Remove message content (but keep metadata) after this many days |
| **Archive before pruning** | Write messages to archive before deletion (enabled by default) |
| **Prune errored messages** | Include errored messages in pruning (disabled by default; by default messages with ERROR, QUEUED, or PENDING status are skipped) |

### Pruning Strategy

The pruner operates in two phases:
1. **Metadata Pruning** - Removes entire messages (metadata, content, custom metadata, attachments, and connector messages) older than the metadata retention period
2. **Content Pruning** - Removes only message content and attachments while preserving metadata, for messages older than the content retention period but newer than the metadata retention period

This allows you to keep lightweight metadata longer than full content. For example:
- Keep content for 7 days (for troubleshooting)
- Keep metadata for 30 days (for audit/reporting)

---

## Message Storage Modes

Message storage settings work together with pruning to control data volume:

| Mode | What's Stored | Pruning Impact |
|---|---|---|
| **Development** | All content types (raw, transformed, encoded, sent, response, maps, etc.) | Largest storage footprint |
| **Production** | Raw, encoded, sent, response, and maps (excludes processed raw, transformed, response transformed, and processed response) | Moderate storage |
| **Raw** | Only raw content (no maps, encoded, sent, or response content; message recovery and durability disabled) | Smaller storage |
| **Metadata** | Only custom metadata and attachments, no message content or maps (message recovery disabled) | Minimal storage |
| **Disabled** | Nothing stored | No pruning needed |

Set storage mode per-channel in the channel properties.

---

## Manual Message Cleanup

### Administrator GUI
1. Open the **Message Browser** for a channel
2. Use filters to find messages
3. Select messages and click **Remove**

### CLI
```bash
# Remove all messages from all channels
clearallmessages

# Reset all channel statistics
resetstats [lifetime]
```

### REST API
```bash
# Remove all messages for a specific channel
curl -k -X DELETE \
  -H "X-Requested-With: OpenIntegrationEngine" \
  -u admin:admin \
  "https://localhost:8443/api/channels/{channelId}/messages/_removeAll"
```

> The `X-Requested-With` header is required on all API requests. Any non-empty value is accepted.

---

## Database Tasks

The **Settings > Database Tasks** panel shows available database cleanup or optimization tasks. Tasks appear when applicable conditions are detected (e.g., legacy tables exist that can be removed). Each task can be triggered manually from the panel.

---

## Performance Considerations

1. **Set appropriate storage modes** - Don't store full content in production unless needed
2. **Enable pruning** - Configure content pruning at 7-14 days and metadata pruning at 30-90 days
3. **Size the database** - Ensure adequate disk space for your message volume
4. **Monitor queue sizes** - Growing queues indicate delivery problems
5. **Use read-write split** - Enable `database.enable-read-write-split = true` for better performance
6. **Connection pool sizing** - Adjust `database.max-connections` based on channel count and throughput

---

## Archiving

When archiving is enabled, the Data Pruner exports messages before deleting them:

- Individual messages are serialized as XML files
- Files can optionally be bundled into compressed archives (ZIP, TAR, etc. via Apache Commons Compress)
- The archive directory, file pattern, and compression format are all configurable
- Attachment inclusion is optional (disabled by default)
- Archives can be extracted back to the filesystem, but there is no built-in re-import to the database

Configure archiving in the Data Pruner settings panel.

---

## Monitoring Database Size

Keep an eye on:
- **Total database size** on disk
- **Per-channel message counts** in the Administrator
- **Queue depths** for destinations
- **Error counts** (errored messages are retained until pruned)

Use the `dump stats "path"` CLI command to export statistics to a file for analysis.

[Back to Home](Home)
