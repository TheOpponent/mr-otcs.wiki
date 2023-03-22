Mr. OTCS version 2.0 has a different workflow from prior versions.

- Rather than a Python script running in unison with a shell script, the Python script handles all tasks itself.
- nginx and ffmpeg now use packaged versions, and the former no longer needs to be compiled.
- The JSON schedule file has new keys.
- The config.ini file has been changed.

# File Structure
**otcs.py** and **ffmpeg.sh** no longer exist. In their place is **main.py**, which spawns and monitors the ffmpeg processes.

The packaged version of nginx from apt will be used instead of a compiled version located in `/usr/local/nginx/`. If this version is installed, it can be safely deleted. nginx will be run as a service rather than invoked directly. 

# New Dependencies
Mr. OTCS now uses the following libraries, which can be installed from your package manager or pip:
- [Fabric](https://www.fabfile.org)
- [MediaInfo](https://mediaarea.net/en/MediaInfo) and pymediainfo
- [Pebble](https://pythonhosted.org/Pebble/)
- psutil
- requests

The installation page includes instructions to satisfy these dependencies.

# config.ini
Refer to **[config_default.ini](https://github.com/TheOpponent/mr-otcs/blob/master/config_default.ini)** for full documentation on each option.

- Two different versions of ffmpeg are used simultaneously: the packaged version from apt, and ffmpeg-hls-pts-discontinuity-reclock, for encoding and RTMP streaming respectively.
    - The original `MEDIA_PLAYER_PATH` option in `[Paths]` must be changed to `/usr/bin/ffmpeg` to use the packaged version. 
    - A new option, `RTMP_STREAMER_PATH` in `[Paths]`, is set to `/usr/local/bin/ffmpeg`, where the latter is compiled to.
    - ffprobe is no longer used, so the `FFPROBE_PATH` option can be deleted.
- `MEDIA_PLAYER_BEFORE_ARGUMENTS` and `MEDIA_PLAYER_AFTER_ARGUMENTS` have been replaced with `MEDIA_PLAYER_ARGUMENTS` in `[VideoOptions]`. The default value for this new option combines the defaults of the originals, using `{file}` as the substitution for the current file from the playlist, `{video_padding}` for the `VIDEO_PADDING` option, and adds `-loglevel fatal` to eliminate the regular updates on encoding progress.
- Two new options, `STREAM_URL` and `RTMP_ARGUMENTS`, are used for the RTMP ffmpeg process. 
    - The `FFMPEG_OUTPUT` option from ffmpeg.sh should be moved into `STREAM_URL` in `[VideoOptions]`, and `RTMP_ARGUMENTS` in `[VideoOptions]` changed if the default ffmpeg command line was changed in ffmpeg.sh. 
    - After migrating these options, otcs.py and ffmpeg.sh can be deleted.
- Several new options in the `[VideoOptions]` section are available for automatically restarting the stream after a certain amount of runtime elapses and playing special videos before and after the restart: `STREAM_TIME_BEFORE_RESTART`, `STREAM_RESTART_WAIT`, `STREAM_RESTART_MINIMUM_TIME`, `STREAM_RESTART_BEFORE_VIDEO`, and `STREAM_RESTART_AFTER_VIDEO`. Two options, `CHECK_URL` and `CHECK_INTERVAL`, are used for periodic network connectivity tests. `STREAM_RESTART_BEFORE_VIDEO`, and `STREAM_RESTART_AFTER_VIDEO` can be set to absolute paths or relative paths to `BASE_PATH`.
- The `[SFTP]` section has been renamed to `[SSH]`, as pysftp is no longer supported. Fabric is used instead for high-level SSH operations to transfer the completed JSON schedule file to a remote location.
- A new option, `VERBOSE` in `[Misc]`, allows for more messages to be written to stdout.

## Summary of Changes
### `[Paths]`
Option | Change
-------|--------
`MEDIA_PLAYER_PATH` | New default is `/usr/bin/ffmpeg`.
New: `RTMP_STREAMER_PATH` | Default is `/usr/local/bin/ffmpeg`, the former default for `MEDIA_PLAYER_PATH`.
`FFPROBE_PATH` | No longer used; can be deleted.

### `[VideoOptions]`
Option | Change
-------|--------
New: `STREAM_URL` | Copy your old stream URL from `FFMPEG_OUTPUT` in ffmpeg.sh.
New: `CHECK_URL` | Default is `https://google.com, https://twitch.tv, https://github.com, https://amazon.com, https://canhazip.com, https://1.1.1.1, https://8.8.8.8`.
New: `CHECK_INTERVAL` | Default is 60.
`MEDIA_PLAYER_BEFORE_ARGUMENTS` | No longer used; see `MEDIA_PLAYER_ARGUMENTS`.
`MEDIA_PLAYER_AFTER_ARGUMENTS` | No longer used; see `MEDIA_PLAYER_ARGUMENTS`.
New: `MEDIA_PLAYER_ARGUMENTS` | Combine `MEDIA_PLAYER_BEFORE_ARGUMENTS`, the keyword `{file}`, and `MEDIA_PLAYER_AFTER_ARGUMENTS`, in that order. The keyword `{video_padding}` is used as the value for arguments on video and audio padding. The old options can be deleted. Additionally, the new default settings for ffmpeg change the `-loglevel` setting to `fatal` to minimize console output.
New: `RTMP_ARGUMENTS` | If you changed the ffmpeg command line in ffmpeg.sh, copy it here.
New: `STREAM_TIME_BEFORE_RESTART`, `STREAM_RESTART_WAIT` | After the stream runs for the amount in minutes in `STREAM_TIME_BEFORE_RESTART`, the stream stops, waits for the amount in seconds in `STREAM_RESTART_WAIT`, and restarts. Defaults are 2879, or 48 hours minus 1 minute; and 10 seconds respectively.
New: `STREAM_RESTART_MINIMUM_TIME` | The stream is guaranteed to run this many minutes and will ignore `%RESTART` and `%INSTANT_RESTART` commands in the playlist if it has been running for less than this amount. Default is 30 minutes.
New: `STREAM_RESTART_BEFORE_VIDEO`, `STREAM_RESTART_AFTER_VIDEO` | These videos in `BASE_PATH`, if defined, play before and after the stream restarts due to `STREAM_TIME_BEFORE_RESTART` expiring or `%RESTART` command in the playlist. Default is blank.

### `[SFTP]`
Rename this section to `[SSH]`.

### `[Misc]`
Option | Change
-------|-------
New: `VERBOSE` | Controls the amount of information printed to stdout. Choose one of the following: `fatal`, `error`, `warn`, `play`, `notice`, `info` (default), `verbose`, `verbose2`
# JSON Schedule
New keys are available that provide more information about the stream. You can update your webpage to use these keys:
- `"program_start_time"`, the time Mr. OTCS started as a Day.js-compatible string. This can be used to calculate how long the stream has been running, not including restarts.
- `"video_start_time"`, the time the current video started.

The objects in the `"coming_up_next"` array contains new keys:
- `"unixtime"`: A Unix timestamp equivalent to the `"time"` value, as a float.
- `"length"`: The length of this video in seconds.

For `"extra"` entries, both of these will be 0.

The older keys are unchanged, so you can continue using your current webpage without any changes.

***
Continue to [[Installation]].