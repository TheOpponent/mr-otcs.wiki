Version 2.2.0 adds a simple e-mail daemon that can send short alert messages for various stream events. All messages sent by the daemon are plaintext.

**Note: The e-mail features are currently in beta. Use at your own risk.**

# Configuration

A new section, `[Mail]`, has been added to **[config_default.ini](https://github.com/TheOpponent/mr-otcs/blob/7a37297bfe5a2394db428f8402330c4a50a52e41/config_default.ini#L269-L400)**. Copy the section to your own **config.ini** file.

Included is a `MAIL_ENV_CONFIG` option to use environment variables instead of entering login information in plaintext. Currently, login via SSL and STARTTLS with a normal password is supported. It is recommended to use the same address for the From and To fields.

At program start, the daemon will test the login information. If authentication fails due to incorrect login information, the daemon will deactivate itself. If login does not succeed for other reasons, such as connection timeout, it will retry the next time an e-mail is generated.

E-mails from Mr. OTCS will start with "[Mr. OTCS]" in the subject. This name can be customized in `MAIL_PROGRAM_NAME` to distinguish messages from multiple Mr. OTCS instances.

# E-mail Alert Triggers

Event triggers currently include:
* `MAIL_ALERT_ON_STREAM_DOWN`: Stream stops due to an error, and Mr. OTCS attempts to recover. Default is True.
* `MAIL_ALERT_ON_STREAM_RESUME`: Stream resumes after recovering from an error. Default is True.
* `MAIL_ALERT_ON_PROGRAM_ERROR`: Mr. OTCS exits due to an unrecoverable error (Only on exceptions caught during main loop; may not always trigger). Default is True.
* `MAIL_ALERT_ON_FILE_NOT_FOUND`: A file in the playlist, `STREAM_RESTART_BEFORE_VIDEO`, or `STREAM_RESTART_AFTER_VIDEO` was not found, but Mr. OTCS is configured not to exit. If `RETRY_ATTEMPTS` is -1, this alert is sent immediately since Mr. OTCS will begin retrying the file infinitely. Since it is likely multiple files could not be found, only one alert of this type will be sent per hour, with a warning to check the `BASE_PATH` to ensure there are no further missing files. Default is True.
* `MAIL_ALERT_ON_REMOTE_ERROR`: An error occurred when trying to upload the schedule file to the remote SSH server. Set to one of:
    * `fail_only` (default) to send an alert if the upload doesn't succeed after `REMOTE_UPLOAD_ATTEMPTS`
    * `all` to send an alert even if it eventually succeeds with a log of errors that occurred before it did
    * `off`
* `MAIL_ALERT_ON_SCHEDULE_ERROR`: An error occurred when generating the schedule, such as upcoming files were not found or could not be read as video files. It is possible that errors with upcoming files may be resolved before they are played, such as a network share temporarily being unavailable. Default is True. These alerts are generated only once per hour or after the maximum length of a schedule defined in `SCHEDULE_UPCOMING_LENGTH`, whichever is longer.
* `MAIL_ALERT_ON_COMMAND`: The playlist reaches a `%MAIL` command. If this is False, `%MAIL` commands are ignored. Default is True.
* `MAIL_ALERT_ON_PLAYLIST_LOOP`: The playlist loops. Default is False. This alert is generated only once per hour.
* `MAIL_ALERT_ON_PLAYLIST_STOP`: The playlist reaches a `%STOP` command and Mr. OTCS exits. Default is True.
* `MAIL_ALERT_ON_PLAYLIST_END`: The playlist reaches the end, and `STOP_AFTER_LAST_VIDEO` is enabled. Default is True.
* `MAIL_ALERT_ON_NEW_VERSION`: A new version of Mr. OTCS is available. Default is True. See **New Version Notifications** below.
* `MAIL_ALERT_ON_NEW_PRERELEASE_VERSION`: A new pre-release version of Mr. OTCS is available. Default is False.
* `MAIL_ALERT_STATUS_REPORTS`: A regular status report containing statistics for the stream and Mr. OTCS. See **Status Reports** below. Default is 7.

If the stream stops due to loss of internet connectivity, no e-mail will be sent for the stream going offline as a result, but an e-mail will be sent after the connection is re-established.

The new `%MAIL` playlist command added in version 2.2.0 can contain a message, such as `%MAIL The halfway point of the schedule is starting.`. The first 50 characters of the message will be included in the subject line, with the full message included in the body.

For alert types that are only generated once per hour, any more such messages generated within the hour will be discarded.

# New Version Notifications
The option `VERSION_CHECK_INTERVAL` in `[Misc]` controls how often new versions are checked. The check is performed even if `MAIL_ALERT_ON_NEW_VERSION` is disabled, with the only notification being given in standard output, which is very likely to be missed. Information on the newest version is stored in **version.json**, and only one e-mail will be sent per version. To reset this notification, delete **version.json**. 

To also get notifications for beta and other pre-release versions, both `MAIL_ALERT_ON_NEW_VERSION` and `MAIL_ALERT_ON_NEW_PRERELEASE_VERSION` must be enabled.

# Status Reports

`MAIL_ALERT_STATUS_REPORTS` can be set to a number of days each status report will be sent. Default period is 7 days (weekly). Set to 0 to disable.

Sample report:
```
This is the regular Mr. OTCS status report.

Report generated: 2024-11-08 23:27:16

Program started: 2024-10-19 00:27:06
Program runtime: 21 days, 10 seconds
Current stream started: 2024-11-07 10:07:02
Current stream duration: 37:20:14
Number of videos played since last stream restart: 84
Total number of videos played: 1184

Stream restarts: 7
Stream errors: 3
Stream downtime: 1 minute, 58 seconds
Stream uptime rate: 99.99%

1 stream error since last report:
2024-11-02 15:08:24 - BackgroundProcessError: RTMP process ended unexpectedly, exit code 234


Generated by Mr. OTCS version 2.2.0.
```
Stream restarts include expected restart events, specifically elapsed time approaching `STREAM_TIME_BEFORE_RESTART`, `%RESTART` and `%INSTANT_RESTART` playlist commands, and pressing Ctrl-C for a manual restart.

Stream errors include any exceptions that cause the stream to restart unexpectedly. Details of such errors are included at the bottom of the report and cleared after the report is generated.