_These instructions are for Mr. OTCS version 2.0. For instructions on older versions, see [Installation on Raspberry Pi (1.x)](https://github.com/TheOpponent/mr-otcs/wiki/Installation-on-Raspberry-Pi-(1.x))._

Mr. OTCS has been tested in Debian Linux, including Raspberry Pi 4B running Raspberry Pi OS Lite Bullseye and Windows 10 via WSL2 running Debian Bullseye.

# Requirements
- Python 3.7 or newer (pre-installed)
- (Recommended) `tmux`: `sudo apt install tmux`
- nginx and the ngnix RTMP module
- ffmpeg
- [ffmpeg-hls-pts-discontinuity-reclock](https://github.com/jjustman/ffmpeg-hls-pts-discontinuity-reclock), a fork of ffmpeg with support for repairing HLS discontinuities
  - This fork and the packaged ffmpeg will be used simultaneously.
  - This fork was created in 2019 and has not been updated since. As of this writing, mainline ffmpeg does not support the discontinuity reclock features of this fork. In the future, it may become incompatible with mainline ffmpeg.

## Raspberry Pi Requirements
- 32-bit Raspberry Pi OS Lite (64-bit is not tested)
- SSH access: To enable SSH, add a blank file named **ssh** to the root of the SD card.
- `gpu_mem=256` in config.txt in the root of the SD card

Starting with Bullseye, Raspberry Pi OS has deprecated the `h264_omx` codec and recommends `h264_v4l2m2m` instead. If you're using Raspberry Pi OS Lite Buster, `h264_omx` can be used there.

Keep in mind that all models of the Raspberry Pi have a limit of 1080p30 for hardware decoding h.264 files.


# Installation
1. Update system: `sudo apt update && sudo apt upgrade`
2. Install Python dependencies: `sudo pip3 install pebble psutil`
      - (Optional) Install `pysftp` to enable uploading the JSON schedule file to a remote server: `sudo pip3 install pysftp`
3. Install nginx and the RTMP module: `sudo apt install nginx libnginx-mod-rtmp`
4. Run nginx service on startup: `sudo systemctl enable nginx`
5. Update the default nginx.conf file to include an `rtmp` directive. In `/etc/nginx/nginx.conf`, add the following to the bottom of the file:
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
6. Clone ffmpeg-hls-pts-discontinuity-reclock and compile. As it will be used only for delivering the encoded video to an RTMP server, no additional libraries will be needed.

   For Debian:
```sh
cd ~ && git clone --depth 1 https://github.com/jjustman/ffmpeg-hls-pts-discontinuity-reclock.git \
 && cd ~/ffmpeg-hls-pts-discontinuity-reclock \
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

   For Raspberry Pi:
```sh
cd ~ && git clone --depth 1 https://github.com/jjustman/ffmpeg-hls-pts-discontinuity-reclock.git \
 && cd ~/ffmpeg-hls-pts-discontinuity-reclock \
 && ./configure \
   --extra-cflags="-I/usr/local/include" \
   --extra-ldflags="-L/usr/local/lib" \
   --extra-libs="-lpthread -lm -latomic" \
   --arch=armel \
   --enable-mmal \
   --enable-libv4l2 \
   --enable-omx \
   --enable-omx-rpi \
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

7. Get the latest .tar.gz file from the [releases](https://github.com/TheOpponent/mr-otcs/releases/latest) and extract it. 
8. Place video files into a single directory. This will be your `BASE_PATH`.
9. Open config.ini and edit for your environment, ensuring that `BASE_PATH` and `STREAM_URL` are changed from their defaults.
    - For Twitch streaming, the ideal `STREAM_URL` can be obtained from https://stream.twitch.tv/ingests/.
    - For non-Raspberry Pi platforms, the `MEDIA_PLAYER_ARGUMENTS` will need to be edited to change the codec from `-c:v h264_v4l2m2m` to `-c:v h264`.
10. Open a `tmux` session to allow it to continue after disconnecting from the terminal: `tmux`
11. Start Mr. OTCS in the `tmux` session: `python3 main.py`
    - Alternate config files, which may contain different stream URLs or video libraries, can be specified as the first command line argument: `python3 main.py alt_config.ini`
12. Press **Ctrl-B**, then **D** to disconnect from the `tmux` session. Run `tmux attach` to connect to it.