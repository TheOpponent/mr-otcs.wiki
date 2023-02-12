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
    - The original `MEDIA_PLAYER_PATH` option must be changed to `/usr/bin/ffmpeg` to use the packaged version. 
    - A new option, `RTMP_STREAMER_PATH`, is set to `/usr/local/bin/ffmpeg`, where the latter is compiled to.
- `MEDIA_PLAYER_BEFORE_ARGUMENTS` and `MEDIA_PLAYER_AFTER_ARGUMENTS` have been replaced with `MEDIA_PLAYER_ARGUMENTS`. The default value for this new option combines the defaults of the originals, using `"{file}"` (with quotes) as the substitution for the current file from the playlist.
- Two new options, `STREAM_URL` and `RTMP_ARGUMENTS`, are used for the RTMP ffmpeg process. 
    - The `FFMPEG_OUTPUT` option from ffmpeg.sh should be moved into `STREAM_URL`, and `RTMP_ARGUMENTS` changed if the default ffmpeg command line was changed in ffmpeg.sh. 
    - After migrating these options, otcs.py and ffmpeg.sh can be deleted.

# JSON Schedule
New keys are available that provide more information about the stream:
- `"stream_start_time"`, the time Mr. OTCS started as a Day.js-compatible string. This can be used to calculate how long the stream has been running.
- `"video_start_time"`, the time the current video started.

The objects in the `"coming_up_next"` array contains new keys:
- `"unixtime"`: A Unix timestamp equivalent to the `"time"` value.
- `"length"`: The length of this video in seconds.

For `"extra"` entries, both of these will be 0.
