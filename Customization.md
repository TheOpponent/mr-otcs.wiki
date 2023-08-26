# Schedule page
As of version 1.4.0, Mr. OTCS writes a JSON file to `SCHEDULE_PATH` (by default named schedule.json), which contains the following keys:
- `coming_up_next` - An array of JavaScript objects in the format:
  ```javascript
  { "type": "normal", "name": "filename", "time": "timestamp", "unixtime": 1676307810.582329, "length": 1000, "extra_info": "" }
  ```
  Element 0 contains the currently playing video, the remaining elements are for upcoming videos.
  - `type` - Either `"normal"` or `"extra"`. Normal entries contain information on a video file that is scheduled to be played as described below. Extra entries have empty strings for `name` and `time` and can be used to insert comments as separators. Extra lines in the playlist begin with a colon `:` — everything that follows is written as a string to `extra_info`.
  - `name` - Name of the video file with the extension stripped, or the substituted name from alt_names.json (see "Alternate video names" below).
  - `time` - Time of day that the video is scheduled to play, relative to local system time in UTC. The timestamp is pre-formatted for compatibility with [Day.js](https://day.js.org). 
  - `unixtime` - A Unix timestamp equivalent to the `time` value, a float. (_New in version 2.0.0._)
  - `length` - Length of this video in seconds, an integer. (_New in version 2.0.0._)
  - `extra_info` - Metadata written after a valid file name in the playlist. To add extra info, add a space and colon ` :` after the filename, as in "Video File.mp4 :Comment for the schedule". Everything that follows is inserted as a string in this key. This can be used to add visible comments to a playlist entry or apply formatting. If no extra info is found, this is a blank string.
- `previous_files` - An array of JavaScript objects in the same format as above, in reverse chronological order. If the script did not output any previous files, this is an empty array.
- `program_start_time` - Date and time Mr. OTCS began, not accounting for any restarts. (_New in version 2.0.0._)
- `video_start_time` - Date and time the current video began. (_New in version 2.0.0._)
- `offset_time` - An integer set in `SCHEDULE_OFFSET` in config.ini. This can be used to calculate an offset for the schedule times. (_New in version 2.1.0._)
- `script_version` - A string containing the version number of the Mr. OTCS script.

See [schedule.json](https://github.com/TheOpponent/mr-otcs/blob/master/schedule.json) in this repository for a sample file with these fields in use.

The included [template.html](https://github.com/TheOpponent/mr-otcs/blob/master/template.html) file parses this JSON file in the same directory and uses the `extra_info` this way:
- For `normal` entries, an entry is written with the timestamp in one line, the `name` in the second line in bold, and the video length in the third line. `extra_info`, if any, is written after the `name` in italics.
- For `extra` entries, the `extra_info` is written in italics with a horizontal rule `<hr>` before and after.

# Alternate video names
By default, Mr. OTCS uses the filename (including subdirectories) of video files with the extension removed for the schedule writing process. To overcome filename and length limitations, a JSON file can be specified in `ALT_NAMES_JSON_PATH`. If a filename without extension has a matching key in this file, its value will replace the filename in the schedule. Values must be strings. Refer to [alt_names_examples.json](https://github.com/TheOpponent/mr-otcs/blob/master/alt_names_examples.json) in this repository for examples.