# Arielzinha Privacy Policy

**Last updated:** December 22, 2026

## Summary

This policy explains what information Arielzinha processes, why it is used, and the limitations of its retention and deletion controls.

- **Identifiers:** Discord user, server, and channel IDs are used for commands, settings, and permissions.
- **Persisted data:** Server settings, user preferences, favorites, integrations, and Last.fm linking data may be stored.
- **Commands and messages:** The bot receives messages to recognize commands and mention-based song requests. Aggregated usage records do not identify the person who issued a command; optional detailed command logging can contain user IDs.
- **Retention:** Usage records and log files have separate retention periods set by the person responsible for configuring the instance. These are not options exposed to bot users and do not establish a global retention period for all data.
- **Third parties:** Operation may involve Discord, Last.fm, music providers, hosting, and infrastructure services.
- **Deletion:** A self-service process is available to erase user-linked data after confirmation. It does not remove all operational records, backups, or data held by third parties.

## 1. Introduction

This Privacy Policy applies to **Arielzinha**, a music bot for Discord, and describes the data processing performed by its implementation.

Actual processing may vary depending on the instance configuration, particularly the database, command logging, technical logs, and enabled integrations.

## 2. Information processed

### 2.1. Discord identifiers and context

During operation, the bot uses identifiers such as:

- The ID of the user executing a command;
- Server (guild) and channel IDs;
- Context information needed to check permissions, roles, channels, and voice-channel presence.

The bot also queries member and voice-state information in real time to operate player features. The implementation uses this information during operation; this policy does not claim that a complete voice-presence history is stored.

### 2.2. Persisted user data

The implementation maintains records associated with user IDs that may include:

- Custom command prefix;
- Favorite links;
- Integration data;
- Tokens or integration credentials when used by related features;
- Recent track information or history;
- Last.fm username, session key, and scrobbling preference;
- Other auxiliary data required by bot features;
- Panel session data, when session persistence is enabled: Discord user ID and username, global name, avatar, associated server information, and creation/last-access times. The internal session identifier is stored as a hash; the raw session cookie or token, Discord token, IP address, and user agent are not stored in this record.

The Last.fm session key is an account-access credential and must be treated as sensitive authentication information.

### 2.3. Persisted server data

Records associated with servers may include:

- Server command prefix;
- Player and controller-channel settings;
- Skins and customizations;
- Roles and settings related to player usage;
- Voice-channel status and listen-along invites;
- Other preferences required by enabled features.

### 2.4. Queues, tracks, and auxiliary data

The bot can save playback queues associated with a user, including track metadata, creation date, and server ID. The implementation writes these queues to local files.

The scrobbling feature also maintains local auxiliary records for tracks that could not be identified or submitted to Last.fm. Local caches of metadata and query results are also used. These files should not be confused with a complete archive of all messages or all user activity.

### 2.5. Messages, commands, usage records, and logs

The bot receives server messages to recognize prefix commands, mentions, and song requests. This does not mean that all messages are archived.

The implementation has separate logging mechanisms:

- **Usage records (`usage_events`):** this operational record is enabled to capture, in aggregate, when and where the bot is used. It may include timestamps, bot ID, server and text/voice channel IDs and names, event type, command or button label, outcome, fixed error label, and latency. Playback events may also include track title and artist, source, duration, the command that enqueued the track, listening time, and the end reason. These records do not include the ID, name, avatar, or other identifiers of the person who issued a command, nor the text entered in a search.
- **`COMMAND_LOG`:** optional and disabled by default. When enabled, it records commands from non-owner users, including `user_id`, `guild_id`, the qualified command name, and summarized parameters. For prefix commands, free text is normally represented by its length; servers explicitly configured in `LOG_DEBUG_GUILDS` may also record limited free text after sanitization and secret redaction.
- **Technical log files:** `LOG_FILE=auto` is the default: daily file logging is enabled outside the Docker image and disabled inside it; the operator can also force `on` or `off`. When enabled, files are stored as `.logs/disnake-YYYY-MM-DD.log`. Retention is set by the instance operator through the `LOG_RETENTION_DAYS` environment variable (183 days by default; accepted range: 30–730 days). `LOG_RETENTION_HOLD=true` suspends pruning of these files.
- **Process output:** diagnostic messages and logs may also appear in the console/standard output. The hosting platform may capture and retain that output according to its own settings.

Usage records have their own retention period, described in Section 5. File logs follow `LOG_RETENTION_DAYS` only when file logging is enabled. These controls do not define a retention period for output captured by the hosting platform or for all other data.

## 3. Purposes of processing

Data is used to:

- Execute commands and control music playback;
- Apply user and server settings, permissions, and preferences;
- Maintain favorites, saved queues, and customization features;
- Link Last.fm accounts and submit tracks when the user enables scrobbling;
- Maintain integrations and related features;
- Diagnose errors, monitor operation, and investigate abuse when the relevant logging features are enabled.

## 4. Third-party services and sharing

Use of the bot may involve:

- **Discord:** the platform through which the bot receives commands, identifiers, server context, and events required by its features.
- **Last.fm:** when configured, the bot uses the Last.fm API to authenticate the account, retrieve information, and submit track data for now playing and scrobbling. This may include artist name, track title, album, duration, and session key.
- **Music services:** depending on the source and feature used, queries and metadata may be processed by services such as Spotify, Deezer, and Lavalink servers configured for the instance.
- **Hosting and database providers:** data may be stored on the operator's local infrastructure or in MongoDB, depending on the instance configuration. Hosting and database providers may have technical access to data under their infrastructure.

We do not sell personal data. The instance operator should assess the third-party services actually enabled and their respective policies and terms.

**Last.fm technical note:** in the reviewed implementation, requests to the API use HTTPS. For authenticated operations, the session key and signature parameters are sent in the body of a POST request rather than in the URL.

## 5. Storage and retention

The implementation supports local TinyMongo storage or MongoDB, depending on configuration. In addition, certain auxiliary data — including scrobble records, caches, and saved queues — is written to local files.

There are separate automatic expiration controls:

- **Usage records (`USAGE_RETENTION_DAYS`):** 30 days by default; the instance operator may set another value from 1 to 365 days. In MongoDB, expiration uses a TTL index; in the local database, a pruning task runs hourly. This applies to the `usage_events` collection, not to other user or server data.
- **Technical log files (`LOG_RETENTION_DAYS`):** 183 days by default; the instance operator may set another value from 30 to 730 days. This applies only to daily `.logs/disnake-YYYY-MM-DD.log` files when `LOG_FILE` has file logging enabled. Pruning runs at startup, when the date changes, and during periodic maintenance. `LOG_RETENTION_HOLD=true` suspends this pruning while enabled.
- **Panel sessions (`PANEL_SESSION_TTL_HOURS` and `PANEL_SESSION_IDLE_MINUTES`):** they expire at whichever limit occurs first: 12 hours maximum lifetime or 60 minutes of inactivity by default. The instance operator may set these limits from 1 to 168 hours and from 5 to 1,440 minutes, respectively. Sessions survive restarts only when `PANEL_SESSION_PERSIST=true` and a persistent secret is configured; in that case, they are stored in MongoDB or a local file. Without a persistent secret, sessions do not survive a restart. With `PANEL_SESSION_PERSIST=false`, persistence is disabled and saved sessions are deleted at the next startup.

`LOG_RETENTION_HOLD` does not suspend expiration of `usage_events`, and `USAGE_RETENTION_DAYS` does not control technical logs. Neither setting defines a retention period for user/server settings, favorites, integrations, saved queues, caches, backups, access logs from other services, or records held by the hosting provider. Those data follow their own mechanisms or depend on operator/provider actions and policies.

Removing the bot from a server stops its operation in that server, but does not automatically remove existing records from the database, local files, backups, or hosting logs.

## 6. Security

The operator should protect database files, backups, environment variables, tokens, and session keys, restricting access to authorized people. Security also depends on the configuration and practices of the hosting and database providers.

This policy should not be interpreted as a guarantee of encryption at rest, encryption in transit across all services, or absolute security. The use of HTTPS for the Last.fm integration does not change the transport or storage practices of other services.

## 7. Requests for access, correction, or deletion

The implementation provides the `/delete_my_data` Discord command and a deletion option in the account area of the web panel. The request requires explicit confirmation; the panel also requires a recently authenticated session. The flow deletes user-linked data from the stores covered by the routine, including account records and personal preferences, integrations and Last.fm linking data, local scrobble records, personal radio settings, custom favorites associated with the user, playlists owned by the user, linked connections, and saved queue files. User references in shared radio stations are anonymized rather than deleting the entire station. Runtime caches, active connections, and panel sessions are also cleared.

This process does not amount to deleting every record related to a person's activity. It does not delete general server settings, aggregated `usage_events` (which do not contain the ID of the person who issued a command, but may contain server/channel IDs and names and track metadata), technical logs, backups, output already captured by the hosting platform, or data held by external services. The process also writes a technical audit line containing the user's ID, request source and outcome, counts, and duration. That line may remain in logs until the applicable file or hosting-platform retention period expires.

If the process reports a partial deletion, some stores could not be cleared; contact the operator through the [official Discord support server](https://dcserver.link/brasilpokedrink). For access or correction requests, or questions about data not covered by the automated process, use the same channel. Do not send passwords, tokens, or session keys.

Deletion of backups and records held by the hosting provider or external services also depends on those providers' policies and available controls.

## 8. Children's privacy

Use of Arielzinha must comply with the age requirements applicable to Discord and the user's region. The operator must not allow use of the service in violation of those requirements.

## 9. Changes to this policy

This policy may be updated to reflect changes to the code, configuration, or services used. The current version will be published in this repository.

## 10. Contact

For questions or requests relating to data processed by an Arielzinha instance, use the [official Discord support server](https://dcserver.link/brasilpokedrink).
