Mr. OTCS version 2.0 has a different workflow from prior versions.

- Rather than a Python script running in unison with a shell script, the Python script handles all tasks itself.
- nginx and ffmpeg now use packaged versions, and the former no longer needs to be compiled.
- The JSON schedule file has new keys.
- The config.ini file has been changed.

# File Structure
**otcs.py** and **ffmpeg.sh** no longer exist. In their place is **main.py**, which spawns and monitors the ffmpeg processes.

The packaged version of nginx from apt will be used instead of a compiled version located in `/usr/local/nginx/`. If this version is installed, it can be safely deleted. nginx will be run as a service rather than invoked directly. 

# config.ini
- Two different versions of ffmpeg are used simultaneously: the packaged version from apt, and ffmpeg-hls-pts-discontinuity-reclock, for encoding and RTMP streaming respectively.
    - The original `MEDIA_PLAYER_PATH` option in `[Paths]` must be changed to `/usr/bin/ffmpeg` to use the packaged version. 
    - A new option, `RTMP_STREAMER_PATH` in `[Paths]`, is set to `/usr/local/bin/ffmpeg`, where the latter is compiled to.
- `MEDIA_PLAYER_BEFORE_ARGUMENTS` and `MEDIA_PLAYER_AFTER_ARGUMENTS` have been replaced with `MEDIA_PLAYER_ARGUMENTS` in `[VideoOptions]`. The default value for this new option combines the defaults of the originals, using `"{file}"` (with quotes) as the substitution for the current file from the playlist, and adds `-loglevel error` to eliminate the regular updates on encoding progress.
- Two new options, `STREAM_URL` and `RTMP_ARGUMENTS`, are used for the RTMP ffmpeg process. 
    - The `FFMPEG_OUTPUT` option from ffmpeg.sh should be moved into `STREAM_URL` in `[VideoOptions]`, and `RTMP_ARGUMENTS` in `[VideoOptions]` changed if the default ffmpeg command line was changed in ffmpeg.sh. 
    - After migrating these options, otcs.py and ffmpeg.sh can be deleted.
- Several new options in the `[VideoOptions]` section are available for automatically restarting the stream after a certain amount of runtime elapses and playing special videos before and after the restart: `STREAM_TIME_BEFORE_RESTART`, `STREAM_RESTART_WAIT`, `STREAM_RESTART_MINIMUM_TIME`, `STREAM_RESTART_BEFORE_VIDEO`, and `STREAM_RESTART_AFTER_VIDEO`. Refer to config_default.ini for instructions on setting these up.
- A new option, `VERBOSE` in `[Misc]`, allows for more messages to be written to stdout.

# JSON Schedule
New keys are available that provide more information about the stream:
- `"stream_start_time"`, the time Mr. OTCS started as a Day.js-compatible string. This can be used to calculate how long the stream has been running.
- `"video_start_time"`, the time the current video started.

The objects in the `"coming_up_next"` array contains new keys:
- `"unixtime"`: A Unix timestamp equivalent to the `"time"` value, as a float.
- `"length"`: The length of this video in seconds.

For `"extra"` entries, both of these will be 0.
