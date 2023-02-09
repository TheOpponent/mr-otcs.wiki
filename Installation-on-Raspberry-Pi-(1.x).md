_The information on this page is an archive and is valid only for pre-2.0 versions of Mr. OTCS and Raspbian Buster. They will not work with current versions._


***


This page describes the process of setting up Mr. OTCS on a headless Raspberry Pi running Raspberry Pi OS Lite 32-bit. (At the time of writing, the Old Timey Computer Show is running on a 32-bit Buster system. Other versions, including 64-bit, have not been tested.) This guide is tested with Raspberry Pi 3 and 4B; earlier models should work but may struggle with higher video resolutions. 

# Requirements
- Adequate cooling for the Raspberry Pi—in my experience, encoding even a 480p30 stream on Raspberry Pi 4B generates a lot of heat and causes throttling without a cooling fan
- Raspberry Pi OS Lite 32-bit
- nginx compiled with the RTMP module
- [ffmpeg-hls-pts-discontinuity-reclock](https://github.com/jjustman/ffmpeg-hls-pts-discontinuity-reclock), a fork of ffmpeg with support for repairing HLS discontinuities
- Python 3.7 or later (pre-installed)
- `moreutils`: `sudo apt-get install moreutils`
- (Recommended) `tmux`: `sudo apt-get install tmux`

# Prerequisites
Keep in mind that all models of the Raspberry Pi have a limit of 1080p30 for hardware decoding h.264 files.

SSH access will be used for all commands. To enable SSH, add a blank file named `ssh` to the root of the SD card.

Raspberry Pi OS Lite uses a small `gpu_mem` value by default, so set `gpu_mem=256` in config.txt in the root of the SD card.

It is recommended that you update system software with `sudo apt-get update && sudo apt-get upgrade` before proceeding.

# Compiling ffmpeg
Follow [this guide](https://pimylifeup.com/compiling-ffmpeg-raspberry-pi/) to compile ffmpeg, but also do the following:

In the "Installing the Packages Needed for FFmpeg" section, add `libomxil-bellagio-dev` to the end of the `sudo apt-get install` command.

In the "Compiling FFmpeg on your Raspberry Pi" section, use the Git link for ffmpeg-hls-pts-discontinuity-reclock `https://github.com/jjustman/ffmpeg-hls-pts-discontinuity-reclock.git` instead of the main ffmpeg source, and in the `./configure` step, change `--enable-librtmp` to `--disable-librtmp`. librtmp is [known to be faulty](http://trac.ffmpeg.org/ticket/7547?cversion=1), so disabling it will prevent files from ending prematurely. ffmpeg's own RTMP functions will be used instead. 

To save on compiling time, you can skip the compiling instructions for libraries you won't need based on the videos you'll use for input and remove their flags from the `configure` command. At minimum, the Fraunhofer FDK AAC library is needed for AAC audio. Remember to run `sudo ldconfig` after compiling the modules. The following minimal command will work for only transcoding MP4 video with AAC audio for Twitch:
```
cd ~ && git clone --depth 1 https://github.com/jjustman/ffmpeg-hls-pts-discontinuity-reclock.git \
  && cd ~/ffmpeg-hls-pts-discontinuity-reclock \
  && ./configure \
    --extra-cflags="-I/usr/local/include" \
    --extra-ldflags="-L/usr/local/lib" \
    --extra-libs="-lpthread -lm -latomic" \
    --arch=armel \
    --enable-mmal \
    --enable-omx \
    --enable-omx-rpi \
    --enable-gpl \
    --enable-libfdk-aac \
    --disable-librtmp \
    --enable-libx264 \
    --enable-nonfree \
    --target-os=linux \
    --enable-pthreads \
    --enable-hardcoded-tables \
    --disable-doc \
  && make -j$(nproc) \
  && sudo make install
```

# Compiling and configuring nginx
Get the necessary programs for building nginx from source:
```
sudo apt-get install -y git build-essential libpcre3 libpcre3-dev libssl-dev zlib1g-dev
```
Get the latest stable version of nginx from http://nginx.org/en/download.html and extract it.
```
wget http://nginx.org/download/nginx-1.19.10.tar.gz
tar -xvzf nginx-1.19.10.tar.gz
```

Get the RTMP module from GitHub: 
```
git clone https://github.com/arut/nginx-rtmp-module.git ~/nginx-rtmp-module
```

Navigate into the nginx directory and compile with the RTMP module:
```
cd nginx-1.19.10 \
  && ./configure --prefix=/usr/local/nginx --with-http_ssl_module --add-module=../nginx-rtmp-module \
  && make -j$(nproc) \
  && sudo make install
```

In your nginx configuration file (`/usr/local/nginx/conf/nginx.conf` if built from source), add the following block to the end using `sudo nano /usr/local/nginx/conf/nginx.conf`:
```
rtmp {
    server {
        listen 1935;
        chunk_size 4000;

        application live {
            live on;
            hls on;
            hls_path /usr/local/nginx/html/hls;
            hls_fragment 3;
            hls_playlist_length 60;

            record off;
        }
    }
}
```

Test the configuration with `sudo /usr/local/nginx/sbin/nginx -t`.

# Configuring otcs.py
Get the latest .tar.gz file from the [releases](https://github.com/TheOpponent/mr-otcs/releases/latest) and extract it, then set ffmpeg.sh executable:
```
tar -xvzf v1.4.0.tar.gz
cd mr-otcs-v1.4.0
chmod +x ffmpeg.sh
```

As of version 1.4.0, configuration is done in INI files. config.ini is the default file, but there is support for multiple configuration files by passing it to otcs.py as the first command line argument: `python3 otcs.py alt_config.ini`. This can be used, for example, to provide different encoding profiles or playlists using the same collection of videos using different paths for the `MEDIA_PLAYLIST` and `PLAY_INDEX_FILE` options. config_default.ini is provided as a reference.

The default values in config.ini for the media player arguments are set for ffmpeg and nginx transcoding and streaming at 720p30. The file contains explanations for the configuration variables, but if you need to change the stream properties:

In the default `MEDIA_PLAYER_AFTER_ARGUMENTS` value, change the numbers in `scale=1280x720,fps=30`, `-b:v 4000k`, and `-b:a 192k` to suit your stream's needs. If you changed the FPS, change the number after `-g` to twice the new FPS.

# Configuring the ffmpeg script
The ffmpeg.sh file in the repository contains a simple loop to run the ffmpeg instance that will stream to the remote RTMP server and log errors to a file. It uses `ts`, a program from `moreutils` to write timestamps into stdout, which are then written into the log file. 

Set `FFMPEG_OUTPUT` in line 3 to the RTMP endpoint (e.g. [Twitch](https://stream.twitch.tv/ingests/)). If you wish, you can change the destination of the log in line 15 from `ffmpeg_error.log` to any other filename.

# Running Mr. OTCS
A typical way to run Mr. OTCS is to use two shells, one running the Python script and another running ffmpeg.sh. For a headless Linux machine like the Raspberry Pi, I recommend `tmux`, a replacement for `screen` that is more stable: `sudo apt-get install tmux`. `tmux` will continue running after disconnecting from the Raspberry Pi.

Run `tmux` to get a new shell. In this shell, run `./ffmpeg.sh` to start nginx and the ffmpeg process to stream to RTMP. It will wait until it receives encoded video in the local RTMP server. 

Create a new window by pressing `Ctrl-B`, then `C` by itself. Run `python3 otcs.py` to begin the transcoder and scheduler. The stream should now proceed.

Press `Ctrl-B` then `N` to navigate between these windows. Press `Ctrl-B` then `D` to detach from tmux, closing it while keeping the processes running in the background.

To reopen the tmux session after disconnecting from SSH, use `tmux attach -t 0`.

# (Optional) Uploading the schedule file to a remote web server
After schedule.json is written, the script can automatically upload it to a remote server. This section assumes SFTP is used to access the server containing the website with the schedule.

Use `sudo pip3 install pysftp` to install `pysftp`, then modify otcs.py:
- Add `import pysftp` after the other `import` and `from` statements at the top of the file.
- Search for this block:
```python
    with open(SCHEDULE_PATH,"w+") as schedule_json:
        schedule_json.write(json.dumps(schedule_json_out))
```
- Add the following block after it, changing the details for your connection:
```python
    with pysftp.Connection('<server address>',username="<username>",password="<password>",private_key="<private key file>") as sftp:
        with sftp.cd("<location on remote server with schedule page>"):
            sftp.put(SCHEDULE_PATH)
```