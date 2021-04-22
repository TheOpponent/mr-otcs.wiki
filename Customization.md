# Schedule page
otcs.py writes a file named schedule.js, which sets a variable named `json_exported`. This JSON contains the following:
- `coming_up_next` - An array of JavaScript objects in the format `{ name: 'filename', time: 'timestamp' }`. The timestamp is pre-formatted for compatibility with [Day.js](https://day.js.org). The first element contains the currently playing video, the remaining elements are for upcoming videos.
- `previous_file` - A string containing the filename of the previously played video.
- `script_version` - A string containing the version of the Mr. OTCS script.
