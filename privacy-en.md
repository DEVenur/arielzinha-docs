# Arielzinha Privacy Policy

**Last updated:** December 22, 2026

## 1. About this policy

This policy explains how **Arielzinha**, a music bot for Discord, handles information when you use the service. It describes what data may be processed, why it is needed, which third parties may be involved, and how you can request deletion.

Some information is used only while the bot is operating. Other information may be retained to provide preferences, integrations, and features across sessions. The data involved also depends on which features you use.

## 2. Information we may process

### Discord data

To respond to commands and operate in servers, Arielzinha uses identifiers and information made available by Discord, such as:

- Your account ID;
- Server and channel IDs and names;
- Information needed to check permissions, roles, and participation in voice channels.

The bot may query member and voice-state information while player features are running. This does not mean that a complete history of your presence in voice channels is stored.

### Account preferences and related information

Depending on the features you use, information associated with your account may be stored, such as a custom prefix, favorite links, preferences, recent track information, personal radio settings, and data required by integrations.

If you link your Last.fm account, your username, session key, and scrobbling preference may be processed. The session key allows the integration to access the linked account and should be protected as an authentication credential.

If you use the web panel, information needed to maintain your session may be processed, such as your Discord user ID and username, global name, avatar, associated server information, and creation and last-access times. The internal session identifier is stored as a hash. The session record does not store the raw session token, Discord token, IP address, or user agent.

### Server settings

To keep the bot working, settings associated with a server may be stored, including its prefix, controller channels, player customizations, roles, and playback preferences.

### Queues, tracks, and auxiliary data

Saved playback queues may contain track metadata, creation dates, and server IDs. The scrobbling feature may also keep auxiliary records for tracks that could not be identified or submitted to Last.fm. Caches may temporarily store metadata and query results.

These records are not a complete archive of all Discord messages or all of your activity.

### Messages, commands, and technical records

Arielzinha receives messages to recognize commands, mentions, and music requests. This does not mean that every message sent in a server is archived.

Aggregated usage records may be kept to monitor the service. They may include timestamps, the server and channels involved, the command or button used, the outcome, latency, and information about the track played. These aggregated records do not identify the person who issued the command and do not include the text entered in a search.

More detailed technical records may also exist. Depending on the service's operating settings, they may include a user ID, the command used, and summarized parameters. In specific diagnostic situations, limited text may also be recorded after processing to remove sensitive information.

Technical log files and messages produced while the service runs may contain additional information. The hosting platform may also collect and retain operational data according to its own practices.

## 3. How we use this information

Information is used to:

- Run commands and control music playback;
- Apply settings, permissions, and preferences;
- Maintain favorites, saved queues, and customizations;
- Link your Last.fm account and submit tracks for now playing and scrobbling when you enable that feature;
- Provide panel features and other integrations;
- Identify errors, monitor service stability, and investigate misuse.

## 4. Third-party services

Arielzinha may rely on external services:

- **Discord:** provides the platform, commands, identifiers, and events required for the bot to operate.
- **Last.fm:** when you link your account, the integration may retrieve information and submit track data such as artist, title, album, and duration.
- **Music services:** depending on the source selected and the feature used, queries and metadata may be processed by services such as Spotify, Deezer, and Lavalink servers.
- **Hosting and database providers:** support the bot's operation and store information needed for its features. Arielzinha is currently hosted by [Altare](https://altare.gg/). As the hosting provider, Altare may process information and files stored on the server, as well as technical data needed to secure and operate its infrastructure. Altare's handling of data under its responsibility is described in its [Privacy Policy](https://altare.gg/en/privacy).

These services receive or process information needed for the features that rely on them, subject to their own operations and policies. Communication with the Last.fm API uses HTTPS; for authenticated operations, the session key is sent in the request body rather than in the URL.

We do not sell personal data.

## 5. Storage and retention

Information may be stored in databases and in files used by the service. Retention depends on the type of information and its purpose.

Aggregated usage records have a default retention period of 30 days, but this period may vary. Technical log files, when kept, have a default retention period of 183 days, which may also vary. Panel sessions normally expire after up to 12 hours or 60 minutes of inactivity, whichever comes first.

These periods do not establish a general retention period for all data. Preferences, settings, favorites, integrations, saved queues, caches, and backups may follow different rules. Hosting providers and external services may also retain their own records under their policies.

Removing Arielzinha from a server stops it from operating in that server, but does not automatically delete information that has already been stored.

## 6. Security

Technical measures are used to protect information handled by the service. However, no system can guarantee absolute security. Data protection also depends on the hosting, database, and third-party services involved.

We do not claim that all data is encrypted at rest or that every service uses the same security mechanisms.

## 7. Your rights and how to request deletion

You can request deletion of information associated with your account by using the `/delete_my_data` command on Discord or the deletion option in the panel's account area. The process requires confirmation. When using the panel, you must also have a recently authenticated session.

The process deletes personal data covered by the deletion routine, including preferences, integration and Last.fm linking data, local scrobble records, personal radio settings, custom favorites, playlists you own, linked connections, saved queues, and panel sessions. References associated with you in shared radio stations are anonymized rather than deleting the entire station.

Deletion does not necessarily remove every operational record. General server settings, aggregated usage records, technical logs, backups, data already collected by the hosting platform, and information held by external services may remain. The process may also create a technical audit record documenting the outcome of your request.

If the process reports that deletion was partial, or if you want to request access to or correction of information, contact us through the [official Discord support server](https://dcserver.link/brasilpokedrink). Do not send passwords, tokens, or session keys.

Deletion of data held directly by external services must also be requested from the relevant providers, under their procedures.

## 8. Children's privacy

Use of Arielzinha must comply with the age requirements applicable to Discord and the laws in your region.

## 9. Changes to this policy

This policy may be updated when there are relevant changes to Arielzinha or to the way information is handled. The current version will be available on this page.

## 10. Contact

For questions or requests relating to privacy and information handled by Arielzinha, use the [official Discord support server](https://dcserver.link/brasilpokedrink).
