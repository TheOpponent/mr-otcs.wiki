# Schedule page
template.html can be edited freely. The sample file has no styling and includes only some JavaScript to write the schedule based on an array of JavaScript objects inserted into it by the Python script. These placeholders are defined:
- `{previous_file}` - A string containing the filename of the previously played video.
- `{js_array}` - An array of JavaScript objects in the format `{ time: 'timestamp', name: 'filename' }`. The timestamp is pre-formatted for compatibility with [Day.js](https://day.js.org). The first element contains the currently playing video, the remaining elements are for upcoming videos.
- `{script_version}` - A string containing the version of the Mr. OTCS script.

If curly braces are needed in the HTML page, they will need to be escaped by doubling the braces `{{` `}}`, due to string interpolation done by Python.