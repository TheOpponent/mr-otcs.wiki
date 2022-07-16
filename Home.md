Welcome to the Mr. OTCS wiki!

# Getting started
- [[Installation on Raspberry Pi]], using ffmpeg and nginx
- [[Installation on Windows]], using VLC (no streaming)

# FAQ
## Why Mr. OTCS?
This script was created to run the [Old Timey Computer Show](https://www.twitch.tv/oldtimeycomputershow), a 24/7 curated showcase of video tapes and films on computers and video games from the 20th century, including history, promotional material, competitions, tutorials, computer art, and other ephemera. It now serves as a demo for Mr. OTCS, which is running on a Raspberry Pi 4 with 4 GB RAM. As of January 2022, its playlist is 15,083 lines long.

The Old Timey Computer Show runs a schedule I chart by hand to run over 250 days before looping. The previous setup consisted of the following:
- [Atomic Pi](https://www.amazon.com/Atomic-Pi-High-Speed-Peripheral/dp/B07N298F2B), a x86-based single-board computer that can run OBS, albeit barely within its capabilities
- [mpv](https://mpv.io), a media player with playlist functionality that better suits a continuously running stream than other players like VLC
- An extremely long M3U playlist with thousands of files

While this setup was able to run a 24/7 stream for nearly two years with some assurance that I would be able to restart the stream where it left off in the event of crashes, the Atomic Pi itself wasn't stable enough for my liking. When I planned the channel's launch, I tried to use the minimum amount of setup to run an unattended stream (i.e. no scripting), and that meant looking for a SBC that could run OBS. Atomic Pi was easily the most affordable, but any time it crashes, I had to reopen mpv and OBS manually. Another feature I wanted for the channel is for a schedule showing the playtimes of the next handful of videos in the playlist, since the entire playlist is crafted in advance. This is theoretically possible using a custom Lua script for mpv, but I put it off because the higher priority was to migrate the streaming setup to Raspberry Pi, which is much better supported and uses less power. 

Unsurprisingly, OBS doesn't run very well even on Raspberry Pi 4, but surprisingly, neither does mpv. This meant the Raspberry Pi wouldn't be able to take advantage of the playlist and video position saving that mpv has and VLC does not. To use Raspberry Pi for streaming videos played one at a time requires a solution to stream to an RTMP server continuously without any breaks between videos. 

I settled for using two ffmpeg processes, one to transcode and output to a local nginx server with the RTMP plugin, and another to mirror it to Twitch. Playing videos one at a time like this allows for videos to be edited when they're not being played, for example to re-encode to fix a problem or change its length, or to replace it with a blank video to remove it from the rotation without interrupting the stream. This wasn't possible with a single ffmpeg process that outputs to an RTMP destination because every time ffmpeg finishes a video, the stream will end.  Two processes allows for a second process to run continuously and receive the outputs of other processes, concatenating them as they arrive without knowing their contents in advance. However, ffmpeg is not able to correct the resulting discontinuities, which meant the stream dies after a single video. Fortunately, [a fork](https://github.com/jjustman/ffmpeg-hls-pts-discontinuity-reclock) exists that does address this long-requested feature, which made this script possible.

In April 2021, I finally decided to combine all the knowledge I gathered over the course of two years running the channel and write a Python script that does everything I want for the channel all at once. I'm often asked how I run this channel, and I'm never really satisfied with the answer I gave prior to the launch of Mr. OTCS, since it's a very ad-hoc solution that depended on little-known embedded hardware. 

## No, I mean, why the name Mr. OTCS?
It's a working name because I couldn't come up with anything different up to when I released it. Kohran Li would name her creations as Mr. {function name} so I just used that scheme.

## The script loses connection to Twitch once a day.
This is a limitation of Twitch. Because VODs cannot be longer than 48 hours, the stream is forcibly stopped after 48 hours. ffmpeg.sh restarts the ffmpeg process streaming to Twitch when this occurs, so the interruption to your viewers is minimal.

## Why does the schedule example look so bland?
I intend for it only to demonstrate the usage of the JSON output from the script. Web design is my weakness, so I make its presentation a low priority. 