Version 2.2.0 adds a simple e-mail daemon that can send short alert messages for various stream events. All messages sent by the daemon are plaintext.

**Note: The e-mail features are currently in beta. Use at your own risk.**

# Configuration
A new section, `[Mail]`, has been added to **[config_default.ini](https://github.com/TheOpponent/mr-otcs/blob/8d9cc20858e1cc3320da770925aff75554c3ebb3/config_default.ini#L256-L331)**. Copy the section to your own **config.ini** file.

Included is a `MAIL_ENV_CONFIG` option to use environment variables instead of entering login information in plaintext. Currently, login via SSL and STARTTLS with a normal password is supported. It is recommended to use the same address for the From and To fields.

At program start, the daemon will test the login information. If authentication fails due to incorrect login information, the daemon will deactivate itself. If login does not succeed for other reasons, such as connection timeout, it will retry the next time an e-mail is generated.

E-mails from Mr. OTCS will start with "[Mr. OTCS]" in the subject. This name can be customized in `MAIL_PROGRAM_NAME` to distinguish messages from multiple Mr. OTCS instances.

# E-mail Alert Triggers
Event triggers currently include:
* `MAIL_ALERT_ON_STREAM_DOWN`: Stream stops due to an error, and Mr. OTCS attempts to recover
* `MAIL_ALERT_ON_STREAM_RESUME`: Stream resumes after recovering from an error
* `MAIL_ALERT_ON_PROGRAM_ERROR`: Mr. OTCS exits due to an unrecoverable error (Only on exceptions caught during main loop; may not always trigger)
* `MAIL_ALERT_ON_COMMAND`: The playlist reaches a `%MAIL` command
* `MAIL_ALERT_ON_PLAYLIST_LOOP`: The playlist loops
* `MAIL_ALERT_ON_PLAYLIST_STOP`: The playlist reaches a `%STOP` command and Mr. OTCS exits
* `MAIL_ALERT_ON_PLAYLIST_END`: The playlist reaches the end, and `STOP_AFTER_LAST_VIDEO` is enabled
* `MAIL_ALERT_ON_NEW_VERSION`: A new version of Mr. OTCS is available
* `MAIL_ALERT_ON_NEW_PRERELEASE_VERSION`: A new pre-release version of Mr. OTCS is available

If the stream stops due to loss of internet connectivity, no e-mail will be sent for the stream going offline as a result, but an e-mail will be sent after the connection is re-established.

The new `%MAIL` playlist command added in version 2.2.0 can contain a message, such as `%MAIL The halfway point of the schedule is starting.`. The first 50 characters of the message will be included in the subject line, with the full message included in the body.

Alerts regarding the playlist looping will be sent only once per hour. Any more such messages generated within the hour will be discarded.

# New Version Notifications
The option `VERSION_CHECK_INTERVAL` in `[Misc]` controls how often new versions are checked. The check is performed even if `MAIL_ALERT_ON_NEW_VERSION` is disabled, with the only notification being given in standard output, which is very likely to be missed. Information on the newest version is stored in **version.json**, and only one e-mail will be sent per version. To reset this notification, delete **version.json**. 

To also get notifications for beta and other pre-release versions, both `MAIL_ALERT_ON_NEW_VERSION` and `MAIL_ALERT_ON_NEW_PRERELEASE_VERSION` must be enabled.