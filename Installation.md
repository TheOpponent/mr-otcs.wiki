_These instructions are for Mr. OTCS version 2.0. For instructions on older versions, see [[Installation on Raspberry Pi (1.x)]]._

Mr. OTCS has been tested in Debian Linux, including Raspberry Pi 4B running Raspberry Pi OS Lite Bullseye and Windows 10 via WSL2 running Debian Bullseye. The instructions below are for Debian.

# Requirements
- Python 3.7 or newer (pre-installed on most Linux distributions)
- nginx and the ngnix RTMP module
- MediaInfo
- Mainline ffmpeg, from official source or your distribution's package manager
- [neckro's ffmpeg fork](https://github.com/neckro/FFmpeg), with patches to support repairing HLS discontinuities
  - This fork and the packaged ffmpeg will be used simultaneously.
  - This fork was created in 2021. As of this writing (August 2023), mainline ffmpeg does not support the discontinuity reclock features of this fork. In the future, it may become incompatible with mainline ffmpeg or fail to compile on newer platforms.
- tmux or another terminal multiplexer

## Raspberry Pi Requirements
- Raspberry Pi OS Lite (32-bit)
    - 64-bit Raspberry Pi OS is not recommended due to stability reasons. Tests with 64-bit Bullseye result in GPU memory errors after several consecutive days of streaming which necessitate a system restart.
- SSH access: To enable SSH, add a blank file named **ssh** to the root of the SD card.
- At least `gpu_mem=128` in config.txt in the root of the SD card — Higher resolutions and framerates may need higher values.

The default `MEDIA_PLAYER_ARGUMENTS` argument specifies `h264_v4l2m2m`, which is the recommended codec for Raspberry Pi OS Bullseye. If you're using Raspberry Pi OS Lite Buster, `h264_omx` can be used there. Raspberry Pi 5 does not have video encoding in hardware, so the software codec `h264` must be used, which will incur higher CPU usage. All previous models of the Raspberry Pi have a limit of 1080p30 for hardware decoding h.264 files.


# Installation
1. Update system: `sudo apt update && sudo apt upgrade`
    - On Raspberry Pi, if `gpu_mem` has not been increased in config.txt, do so now: `sudo nano /boot/config.txt` and add `gpu_mem=128` at the bottom of the file, then `sudo reboot`. You can set this number higher if your Rasbperry Pi has more RAM. See the [Raspberry Pi documentation](https://www.raspberrypi.com/documentation/computers/config_txt.html#gpu_mem) for more information.
2. Install ffmpeg, `libmediainfo0v5` package, nginx, the RTMP module, tmux, pip, and Git: `sudo apt install ffmpeg libmediainfo0v5 nginx libnginx-mod-rtmp python3-pip tmux git`
    - _(Advanced)_ For developers, install `python3-venv` package as well from apt or pip.
3. Run nginx service on startup: `sudo systemctl enable nginx`
4. Update the default nginx.conf file to include an `rtmp` directive. In `/etc/nginx/nginx.conf`, add the following to the bottom of the file:
```nginx
rtmp {
   server {
       listen 1935;
       chunk_size 4000;

       application live {
           live on;
           hls on;
           hls_path /var/www/html/hls;
           hls_fragment 3;
           hls_playlist_length 60;

           record off;
       }
   }
}
```
5. Reload the nginx service: `sudo service nginx reload`
6. Clone neckro's ffmpeg fork and compile. As it will be used only for delivering the encoded video to an RTMP server, no additional libraries will be needed.

For 32-bit Raspberry Pi OS:
```sh
cd ~ && git clone --depth 1 https://github.com/neckro/FFmpeg.git \
 && cd ~/FFmpeg \
 && ./configure \
   --extra-cflags="-I/usr/local/include" \
   --extra-ldflags="-L/usr/local/lib" \
   --extra-libs="-lpthread -lm -latomic" \
   --arch=armel \
   --enable-mmal \
   --enable-gpl \
   --disable-librtmp \
   --enable-nonfree \
   --target-os=linux \
   --enable-pthreads \
   --enable-hardcoded-tables \
   --disable-doc \
 && make -j$(nproc) \
 && sudo make install
```

For 64-bit Raspberry Pi OS:
```sh
cd ~ && git clone --depth 1 https://github.com/neckro/FFmpeg.git \
 && cd ~/FFmpeg \
 && ./configure \
   --extra-cflags="-I/usr/local/include" \
   --extra-ldflags="-L/usr/local/lib" \
   --extra-libs="-lpthread -lm -latomic" \
   --arch=arm64 \
   --enable-gpl \
   --disable-librtmp \
   --enable-nonfree \
   --target-os=linux \
   --enable-pthreads \
   --enable-hardcoded-tables \
   --disable-doc \
 && make -j$(nproc) \
 && sudo make install
```

For non-Raspberry Pi Debian:
```sh
cd ~ && git clone --depth 1 https://github.com/neckro/FFmpeg.git \
 && cd ~/FFmpeg \
 && ./configure \
   --extra-cflags=-I/usr/local/include \
   --extra-ldflags=-L/usr/local/lib \
   --extra-libs='-lpthread -lm -latomic' \
   --enable-gpl \
   --disable-librtmp \
   --enable-nonfree \
   --target-os=linux \
   --enable-pthreads \
   --enable-hardcoded-tables \
   --disable-doc \
 && make -j$(nproc) \
 && sudo make install
```

7. Get the latest .tar.gz file from the [releases](https://github.com/TheOpponent/mr-otcs/releases/latest), extract it, and change directory into it.
9. Install Python dependencies (except Pebble) with one of these methods: 
    - From apt (recommended): `sudo apt install fabric python3-psutil python3-pymediainfo python3-requests`
    - From pip:
        - _(Advanced)_ For developers, create a venv first: `python3 -m venv .venv && source .venv/bin/activate`
        - `pip install --upgrade pip && pip install -r requirements.txt`
        - This will also install freezegun, which is required to run the unit tests.
10. Install Pebble 5.0.3 from pip, as the packaged version (4.6.0) is currently not compatible with this script: `pip install pebble`
    - If you have issues with SSH upload, install Paramiko version 3.2.0 from pip as well: `pip install paramiko==3.2.0`
11. Place video files and subdirectories into a single directory. This will be your `BASE_PATH`.
12. Create a copy of **config_default.ini** and name it **config.ini**. Edit for your environment, ensuring that `BASE_PATH` and `STREAM_URL` are changed from their defaults.
    - For Twitch streaming, the ideal `STREAM_URL` can be obtained from https://help.twitch.tv/s/twitch-ingest-recommendation.
    - For non-Raspberry Pi platforms, the `MEDIA_PLAYER_ARGUMENTS` will need to be edited to change the codec from `-c:v h264_v4l2m2m` to `-c:v h264`.
    - Multiple config files can be created which may contain different stream URLs or video libraries. These can override the default config file by specifying it as the first command line argument.
    - `VIDEO_PADDING` should be at least 1 when using ffmpeg. Setting it to 0 may cause encoding to silently fail at the end of the first video.
    - _(Advanced)_ You can set the environment variable `MR_OTCS_CONFIG_INI` to change the location of the default config file.
13. Create a text file named **playlist.txt** and insert video file names you wish to broadcast in order. Include subdirectories where applicable.
    - Alternatively, read the instructions in **playlist_default.txt** and then rename it to **playlist.txt**.

# Writing the Playlist
There are three types of entries that can be written in the playlist text file.
- **Normal** entries, which are simply video file names. Videos can be absolute paths or relative to `BASE_PATH`. Subdirectories in `BASE_PATH` must be included as well, such as "Subdirectory/Video file.mp4"
    - Comments can be attached to normal entries. Add a space and a colon ` :` after the file name: "Video file.mp4 :Comment". Everything after the colon will be included in the schedule JSON file in a key named `extra_info`, to be processed by the webpage in any way you see fit. This can include notes about the video or data on how to render this entry in the browser.
- **Extra** entries, which are comments by themselves that will be included in the schedule JSON file. These start with a colon `:` and are otherwise the same as comments in normal entries, except without a video associated with them. Uses for this include delineating blocks of programming or sending time-based messages in the schedule page.
- **Command** entries, which control the stream directly. These start with a percent sign `%`. These are the currently supported commands:
    - `%RESTART`, which forces the stream to restart. If the `STREAM_RESTART_BEFORE_VIDEO` or `STREAM_RESTART_AFTER_VIDEO` options are set, they will be played.
    - `%INSTANT_RESTART`, which forces the stream to restart but ignores `STREAM_RESTART_BEFORE_VIDEO` and `STREAM_RESTART_AFTER_VIDEO`. This can be used to define custom bumpers.
    - `%MAIL`, which sends an e-mail alert when reached. This can be followed with a message to be included in the alert. See [E-Mail Alerts](https://github.com/TheOpponent/mr-otcs/wiki/E%E2%80%90Mail-Alerts) for more information.
    - `%STOP`, which will end the stream when reached. The playlist will resume from the next line.
- Comment lines starting with `#`, `;`, or `//` will be ignored. Blank lines will also be ignored.

 **[playlist_example.txt](https://github.com/TheOpponent/mr-otcs/blob/master/playlist_example.txt)** includes these instructions on inputting additional entry types. 

See [[Customization]] for further instructions on personalizing your installation, including how to substitute video file names with any other name in the JSON schedule file.

# Running Mr. OTCS
The recommended usage of Mr. OTCS is on a headless Raspberry Pi with SSH access running Python in tmux or another terminal multiplexer. For other use cases, simply running `python3 main.py` with an optional path to an alternate config file will begin the script.

## Running Manually
1. Open a tmux session to allow it to continue after disconnecting from the terminal: `tmux`
2. In the tmux session, ensure you're in the Mr. OTCS directory.
    - If you created a venv and installed dependencies into it, activate the venv: `source .venv/bin/activate`
3. Start Mr. OTCS: `python3 main.py`
    - Alternate config files can be specified as the first command line argument: `python3 main.py alt_config.ini`
4. Press **Ctrl-B**, then **D** to disconnect from the tmux session. Run `tmux attach` to connect to it. Refer to the [tmux repository](https://github.com/tmux/tmux/wiki) for more information.

## Running on Boot
This assumes a user is logged in automatically on reboot. On Raspberry Pi, the default user `pi` is logged in automatically unless the system is configured not to.
1. Edit the default user's crontab: `crontab -e`
2. Add this line to the bottom of the file: `@reboot tmux new-session -d 'python3 /home/pi/mr-otcs/main.py'`
    - If you created a venv and installed dependencies into it, use this line instead: `@reboot tmux new-session -d 'source /home/pi/mr-otcs/.venv/bin/activate && python3 /home/pi/mr-otcs/main.py'`
    - Change the path to the location of main.py as necessary.
    - Alternate config files can be specified as the first command line argument for `python3` following main.py.
3. This will start a tmux session on boot for the current user. Run `tmux attach` to connect to it.
4. Reboot, or follow the Running Manually instructions above.
