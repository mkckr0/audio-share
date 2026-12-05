# Audio Share Plus

A fork of [Audio Share](https://github.com/mkckr0/audio-share) by [mkckr0](https://github.com/mkckr0), licensed under Apache 2.0. Thanks to the original author for the project. This fork adds Opus streaming, lower latency, a loudness enhancer, and a sturdier playback pipeline. Modified files are marked as changed per the license. Original copyright notices are kept.

<p align="center">
    <img src="metadata/en-US/images/icon.png" width="20%" alt="metadata/en-US/images/icon.png">
</p>

[![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/outusuke/audio-share-plus?logo=github)](https://github.com/outusuke/audio-share-plus/releases/latest)
[![F-Droid](https://img.shields.io/f-droid/v/io.github.mkckr0.audio_share_app?logo=F-Droid)](https://f-droid.org/packages/io.github.mkckr0.audio_share_app)
[![GitHub license](https://img.shields.io/github/license/outusuke/audio-share-plus)](https://img.shields.io/github/license/outusuke/audio-share-plus)
[![GitHub Release Date](https://img.shields.io/github/release-date/outusuke/audio-share-plus)](https://img.shields.io/github/release-date/outusuke/audio-share-plus)
[![GitHub last commit](https://img.shields.io/github/last-commit/outusuke/audio-share-plus)](https://img.shields.io/github/last-commit/outusuke/audio-share-plus)
[![GitHub contributors](https://img.shields.io/github/contributors/outusuke/audio-share-plus)](https://img.shields.io/github/contributors/outusuke/audio-share-plus)
[![GitHub commit activity](https://img.shields.io/github/commit-activity/y/outusuke/audio-share-plus)](https://img.shields.io/github/commit-activity/y/outusuke/audio-share-plus)
[![GitHub Repo stars](https://img.shields.io/github/stars/outusuke/audio-share-plus?style=flat)](https://img.shields.io/github/stars/outusuke/audio-share-plus)
[![GitHub forks](https://img.shields.io/github/forks/outusuke/audio-share-plus?style=flat)](https://img.shields.io/github/forks/outusuke/audio-share-plus)
[![GitHub watchers](https://img.shields.io/github/watchers/outusuke/audio-share-plus?style=flat)](https://img.shields.io/github/watchers/outusuke/audio-share-plus)
[![GitHub language count](https://img.shields.io/github/languages/count/outusuke/audio-share-plus)](https://img.shields.io/github/languages/count/outusuke/audio-share-plus)
[![GitHub top language](https://img.shields.io/github/languages/top/outusuke/audio-share-plus)](https://img.shields.io/github/languages/top/outusuke/audio-share-plus)
[![GitHub repo size](https://img.shields.io/github/repo-size/outusuke/audio-share-plus)](https://img.shields.io/github/repo-size/outusuke/audio-share-plus)
[![GitHub all releases](https://img.shields.io/github/downloads/outusuke/audio-share-plus/total?logo=github)](https://img.shields.io/github/downloads/outusuke/audio-share-plus/total)
[![Download Audio Share](https://img.shields.io/sourceforge/dt/audio-share.svg?logo=sourceforge)](https://sourceforge.net/projects/audio-share/files)
[![GitHub issues](https://img.shields.io/github/issues/outusuke/audio-share-plus)](https://img.shields.io/github/issues/outusuke/audio-share-plus)
[![GitHub closed issues](https://img.shields.io/github/issues-closed/outusuke/audio-share-plus)](https://img.shields.io/github/issues-closed/outusuke/audio-share-plus)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/outusuke/audio-share-plus)](https://img.shields.io/github/issues-pr/outusuke/audio-share-plus)
[![GitHub closed pull requests](https://img.shields.io/github/issues-pr-closed/outusuke/audio-share-plus)](https://img.shields.io/github/issues-pr-closed/outusuke/audio-share-plus)
[![Release](https://github.com/outusuke/audio-share-plus/actions/workflows/release.yml/badge.svg)](https://github.com/outusuke/audio-share-plus/actions/workflows/release.yml)
[![GitHub number of milestones](https://img.shields.io/github/milestones/open/mkckr0/audio-share)](https://github.com/mkckr0/audio-share/milestones?state=open)
[![GitHub milestone details](https://img.shields.io/github/milestones/progress-percent/mkckr0/audio-share/3)](https://github.com/mkckr0/audio-share/milestone/3)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fmkckr0%2Faudio-share.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fmkckr0%2Faudio-share?ref=badge_shield)

<a href="https://github.com/outusuke/audio-share-plus/releases/latest"><img src="https://raw.githubusercontent.com/Ehviewer-Overhauled/Art/master/get-it-on-github.svg" height="75"></a>
<a href="https://f-droid.org/packages/io.github.mkckr0.audio_share_app"><img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png" height="75"></a>

<a href="https://sourceforge.net/projects/audio-share/files"><img alt="Download Audio Share" src="https://a.fsdn.com/con/app/sf-download-button?button_size=2x" width=276 height=48></a>

Audio Share can share Windows/Linux computer's audio to Android phone over network, so your phone becomes the speaker of computer. (You needn't buy a new speaker😄.)


## Screenshots

<img src="docs/img/win_01.png" width="45%" alt="docs/img/win_01.png">&nbsp;
<img src="docs/img/win_02.png" width="45%" alt="docs/img/win_02.png">

<img src="metadata/en-US/images/phoneScreenshots/1.png" width="30%" alt="metadata/en-US/images/phoneScreenshots/1.png">&nbsp;
<img src="metadata/en-US/images/phoneScreenshots/2.png" width="30%" alt="metadata/en-US/images/phoneScreenshots/2.png">&nbsp;
<img src="metadata/en-US/images/phoneScreenshots/3.png" width="30%" alt="metadata/en-US/images/phoneScreenshots/3.png"><br/>
<img src="metadata/en-US/images/phoneScreenshots/4.png" width="30%" alt="metadata/en-US/images/phoneScreenshots/4.png">&nbsp;
<img src="metadata/en-US/images/phoneScreenshots/5.png" width="30%" alt="metadata/en-US/images/phoneScreenshots/5.png">


## Requirements
- A PC with Windows or Linux as the server.
    - Windows 10+ x86_64 with latest [Microsoft Visual C++ 2015-2022 Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) ([vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe)).
    - Linux with PipeWire.
- The audio player on PC can work normally. That's to say that you should have a sound card and the audio endpoint is in available state. Otherwise, you need some [extra setups](#extra-setups-for-no-audio-endpoint).
- The phone with Android 6.0(API 23)+.
- The network (e.g. Wi-Fi or USB tethering) that the phone can connect with the PC.

## Usage for Windows GUI
- Download APK file and AudioShareServer.exe from [latest release](https://github.com/outusuke/audio-share-plus/releases/latest).
- Open the AudioShareServer.exe on your computer. The default arguments may work well. But you may still have to check the "Host" part. It's normally the LAN address, such as `192.168.xxx.xxx`. Make sure your phone can connect your computer over this IP address. Then Click "Start Server" button.
- Install APK to your phone and open it. Modify the "Host" part to make sure it's same as the value of previous step, such as `192.168.xxx.xxx`. Click "▶" button and enjoy the audio🎶.


## Usage for Windows/Linux CMD
- Download the `audio-share-server-cmd-windows.zip` for Windows, the `audio-share-server-cmd-linux.tar.gz` for Linux.
- Uncompress the archive file.
- Just run `as-cmd -b` to start the server. It will use the first LAN address as the host with the port `65530` and select a default audio endpoint. Most of the time, it works fine. If not, then use `as-cmd -h` to see the help, and set the proper arguments.
- The Windows will ask you to add firewall rules automatically while Linux won't. So if your Linux distribution enables firewall, you need to configure firewall manually.
- Install APK to your phone and open it. Modify the "Host" part to make sure it's same as the value of previous step, such as `192.168.xxx.xxx`. Click "▶" button and enjoy the audio🎶.


## Linux GUI
The `audio-share-server-cmd-linux.tar.gz` release also contains `audio-share-gui.py`, so you can run `python3 audio-share-gui.py` from the extracted folder and press Install…. `python3 linux-gui/audio-share-gui.py` opens a GTK 4 window for `as-cmd`. Install… copies `as-cmd` to `~/.local/bin/audioshare` and adds an app menu entry. Details in [linux-gui/README.md](linux-gui/README.md).

## Finding the server from the app
Run the server with `--discovery` (for example `as-cmd -b --discovery`) and tap **Find servers** in the app. The app lists the servers on your Wi-Fi, and tapping one fills in the host and port. The server answers on UDP port 65531, but only to devices on private networks. It needs a network that allows broadcast, so guest Wi-Fi and routers with client isolation usually block it. Allow UDP port 65531 in your firewall if nothing shows up. Discovery is IPv4 only and off by default.


## IPv6
Pass an IPv6 address to `--bind`, in brackets if you add a port: `as-cmd -b --bind=[2001:db8::1]:65530`. `--bind=::` listens on IPv6 and IPv4 at once. Without `--bind`, the server picks a private IPv4 address, and only falls back to a global IPv6 address when the computer has no IPv4 one. Link-local `fe80::` addresses need a zone such as `%wlan0` and haven't been tested, so use a global or unique-local address. The Windows GUI server only lists IPv4 addresses.


## Audio Compression (Opus)
The command line server sends 20 ms Opus packets by default (128 kbit/s, change it with `--bitrate=<kbps>`), which is far lighter on Wi-Fi than raw PCM. To send uncompressed PCM instead, pass `--compression=none`:
```sh
as-cmd -b                          # Opus, 128 kbit/s
as-cmd -b --bitrate=96             # Opus, 96 kbit/s
as-cmd -b --compression=none       # raw PCM, for older apps
```
- The app asks for Opus when it connects, and the server only sends it to apps that asked. Older apps connected to the same server just get uncompressed PCM.
- Layouts with more than two channels are downmixed to stereo (the LFE channel is dropped). Opus is always 48 kHz, so other capture rates are resampled.
- The app shows the codec, lost and late packets, dropped packets and underruns under the playback status.
- If the server was built without Opus support, it defaults to PCM.
- The app hides one to three lost Opus packets by repeating and fading the last frame. The Latency / Stability slider on the Audio tab picks how much buffering it keeps (see [Audio Settings](#audio-settings-android)).
- The Windows GUI server sends Opus at 128 kbit/s by default. Pick another bitrate, or uncompressed PCM, in the Compression box on the Server tab.


## Audio Settings (Android)
These are on the app's Audio tab. They only change playback on the phone.

- **Latency / Stability**: Low latency, Balanced or Stable. The app waits 20 ms, 60 ms or 150 ms of audio before it starts playing. A bigger buffer survives Wi-Fi hiccups but adds delay. The app also raises its buffer by itself after underruns. Stable releases the Wi-Fi lock and asks Android for its power-saving deep-buffer output.
- **Buffer Scale**: a multiple of the minimum buffer size Android reports for the audio track. Higher values are safer against crackling and add delay.
- **Volume (Linear Gain)**: the app's own volume. It doesn't change the system volume.
- **Loudness Enhancer**: extra gain in mB, up to 3000. It doesn't change the system volume. Too much loudness will hurt your ears. With it on, the app doesn't ask for the low-latency output, because effects usually can't attach to it.


## Battery Saving (Silence Detection)
When nothing is playing on the computer, the server stops sending audio after 2 seconds of silence and starts again as soon as sound is captured. The phone app pauses its audio output while no data arrives, so both the Wi-Fi radio and the audio hardware can idle.
```sh
as-cmd -b --silence-timeout=5      # wait 5 s of silence before pausing
as-cmd -b --silence-timeout=0      # always stream, even silence
```
- Short pauses (for example between tracks) shorter than the timeout don't interrupt the stream.
- The TCP heartbeat is skipped while audio flows and slows to every 20 s during silence, so the connection stays up and resuming is instant. Older apps keep the 3 s heartbeat.


## Configure Firewall Rules on Linux
### Add rules
```sh
address=192.168.3.2 # change it.
port=65530 # change it.
sudo firewall-cmd --add-rich-rule="rule family=ipv4 destination address=$address port port=$port protocol=tcp accept"
sudo firewall-cmd --add-rich-rule="rule family=ipv4 destination address=$address port port=$port protocol=udp accept"
sudo firewall-cmd --runtime-to-permanent
```
### Check rules
```sh
sudo firewall-cmd --list-rich-rules
```
Output:
```sh
rule family="ipv4" destination address="192.168.3.2" port port="65530" protocol="tcp" accept
rule family="ipv4" destination address="192.168.3.2" port port="65530" protocol="udp" accept
```
### Remove rules
```sh
address=192.168.3.2 # change it.
port=65530 # change it.
sudo firewall-cmd --remove-rich-rule="rule family=ipv4 destination address=$address port port=$port protocol=tcp accept"
sudo firewall-cmd --remove-rich-rule="rule family=ipv4 destination address=$address port port=$port protocol=udp accept"
sudo firewall-cmd --runtime-to-permanent
```


## About Audio Format
There are two kinds of audio format:

- Capture audio format
- Transfer audio format

With `--compression=none` (and for older apps) the transfer audio format is uncompressed PCM, the same as the capture audio format. With Opus, the default for both servers, the stream is 48 kHz Opus that the app decodes to 16-bit PCM; see [Audio Compression (Opus)](#audio-compression-opus).

You can open `server.log` to see the transfer audio format.
```
[2024-10-26 14:52:48.967] [info] AudioFormat:
encoding: ENCODING_PCM_16BIT
channels: 2
sample_rate: 44100
```
As shown above, the encoding is `16 bit integer PCM`, the channel count is `2`, and sample rate is `44.1kHz`.

On Android, AudioTrack API only support the PCM audio formats listed below:
```
ENCODING_PCM_FLOAT
ENCODING_PCM_8BIT
ENCODING_PCM_16BIT
ENCODING_PCM_24BIT_PACKED
ENCODING_PCM_32BIT
```
https://developer.android.com/reference/android/media/AudioFormat#encoding

Audio Share support these 5 kinds of PCM format, but whether specific format is available depends on the audio endpoint.

On Windows, the default capture audio format depends on the audio endpoint's default format. You may change it by setting Sound Panel(`mmsys.cpl`). In Sound Panel's `Playback` tab, right click one available endpoint, and open Properties Panel, and select `Advanced` tab, and change `Default Format` and click `Apply`. This can be also done in `Realtek Audio Console`, if you use a Realtek audio card. The capture audio format must has the same channels and sample rate with the audio endpoint. So if you want to change them, you can only open Sound Panel and set default format. To be compatible with Linux, the `as-cmd` can still set the `--channels` or `--sample-rate` on Windows. However, it will fallback to the proper audio format, because it doesn't support the expected in most cases.

https://learn.microsoft.com/en-us/windows/win32/coreaudio/device-formats

On Linux, the default capture audio format could have been given by PipeWire completely. However, the default audio encoding may be planar, such as `SPA_AUDIO_FORMAT_F32P`. Android's AudioTrack can't play it. So the default audio encoding is forced to `SPA_AUDIO_FORMAT_F32_LE`(32 bit float PCM with little endian). The default channels and sample rate are untouched and given by PipeWire.

Note that decrease the encoding bitwise or sample rate can decrease network bandwidth, but can also increase the blank noise, also known as audio loss.


## About Volume
The final volume that you hear is affected by the following volume:

- PC system volume.
- Audio player volume on PC.
- Android system media volume.
- "Audio Volume" on Android app.
- "Loudness Enhancer" on Android app.

**They are all independent.** If you max the volume of your PC and audio player, and still feel it's not enough, but don't want to change the Android system volume, you can increase "Loudness Enhancer" on app's Settings. It won't affect the system volume. The "Audio Volume" on app can decrease the volume you hear without changing system volume.

**Too much loudness will hurt your ear!!!** "Loudness Enhancer" has a limit of `3000mB`. It's enough for most cases. If you still need more loudness, just directly change Android system volume.


## Extra Setups for "No Audio Endpoint"
### For Windows
#### Method 1: Make audio endpoint available when speaker doesn't plug in
Realtek sound card can make audio endpoint available when speaker doesn't plug in. Just open Realtek Audio Console, select "Device advanced settings" tab, and switch on "Disable front panel front popup dialog" option. Then the audio endpoint will show up. Other sound card may have similar options. If you can't find, then turn to Method 2.

#### Method 2: Install a third-party virtual audio device driver
At present, I haven't find a way to create virtual audio endpoint. The only way to achieve it is to write a virtual audio device driver. But it need a EV Code Signing Certificate to sign it. Otherwise, user can't install it. I don't want to pay for it. And there are many existed third-party virtual audio device drivers. You can find one or post one that you know at [Virtual Audio Device Driver on Windows](https://github.com/mkckr0/audio-share/discussions/59). Generally, a driver has an INF file. Right click it and click "Install" to install it.

### For Linux
Thanks to PipeWire, it's very easy for Linux to create a virtual audio endpoint, even without a root privilege. Just copy the below config to `~/.config/pipewire/pipewire.conf.d/audio-share-sink.conf`
```
context.objects = [
    {   factory = adapter
        args = {
           factory.name     = support.null-audio-sink
           node.name        = "Audio Share Sink"
           media.class      = Audio/Sink
           object.linger    = true
           audio.position   = [ FL FR ]
           priority.session = 1009
           priority.driver  = 1009
           monitor.channel-volumes = true
           monitor.passthrough = true
        }
    }
]
```
Then run `systemctl --user restart pipewire` to restart the PipeWire service.  
Finally, you can see the added endpoint "Audio Share Sink".
```sh
[abc@localhost ~]$ as-cmd -l
[2024-03-17 22:46:14.563] [info] pipewire header_version: 0.3.48, library_version: 0.3.67
endpoint_list:
        * id: 30   name: Audio Share Sink
total: 1
```


## Known Issues

### Some phones can't decode Opus

The app decodes Opus with Android's `MediaCodec`, and a few vendor builds ship without a working Opus decoder. The app checks for one before connecting and, if it finds none, asks the server for raw PCM instead. Playback then works but uses more Wi-Fi bandwidth.

### The quick settings tile can't start playback directly

[Restrictions on starting a foreground service from the background](https://developer.android.com/develop/background-work/services/foreground-services#bg-access-restrictions)  
Turns off or ignore battery optimizations can let it work.


## Compile from source

- Android App
    - Install JDK 17 manually or by Andorid Studio.
    - Android Studio will import all dependencies automatically.

- Server MFC
    - vcpkg is required for install dependencies.
    - Run `vcpkg install asio protobuf opus spdlog[wchar] wil nlohmann-json` to install deps. The vcpkg triplet is `x64-windows-static-md`.
    - Visual Studio 2022 with "Desktop development with C++" workload and "C++ MFC for latest v143 build tools (x86 & x64)" option is required for compiling.

- Server CMD
    - CMake and a compiler support C++20 is required. Linux also need `libpipewire-dev` or `pipewire-devel`.
    - Install vcpkg, and set `VPCKG_ROOT` env. This env is required by `CMakePresets.json`.
    - Run `vcpkg install asio protobuf cxxopts` to install deps. The vcpkg triplet is `x64-windows-static-md` for Windows, `x64-linux` for Linux. In addition, Windows need run `vcpkg install spdlog[wchar] wil`, and Linux need run `vcpkg install spdlog`.
    - Run `cmake --preset linux-Release` to configure.
    - Run `cmake --build --preset linux-Release` to build. The `as-cmd` is located at `out/install/linux-Release/bin/as-cmd`.
    - For Windows, replace `linux` to `windows` in previous two steps.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=outusuke/audio-share-plus&type=Date)](https://star-history.com/#outusuke/audio-share-plus&Date)

## License
This project is licensed under the [Apache-2.0 license](https://opensource.org/license/apache-2-0) .
```
   Copyright 2022-2024 mkckr0 <https://github.com/mkckr0>

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fmkckr0%2Faudio-share.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2Fmkckr0%2Faudio-share?ref=badge_large)


## Used Third-party Libraries

- [Asio](https://github.com/chriskohlhoff/asio) licensed under the [BSL-1.0 license](http://www.boost.org/LICENSE_1_0.txt)
- [nlohmann/json](https://github.com/nlohmann/json) licensed under the [MIT license](https://github.com/nlohmann/json/blob/develop/LICENSE.MIT)
- [WIL](https://github.com/microsoft/wil) licensed under the [MIT license](https://github.com/microsoft/wil/blob/master/LICENSE)
- [Protocol Buffers](https://github.com/protocolbuffers/protobuf) licensed under the [LICENSE](https://github.com/protocolbuffers/protobuf/blob/main/LICENSE)
- [spdlog](https://github.com/gabime/spdlog) licensed under the [MIT license](https://github.com/gabime/spdlog/blob/v1.x/LICENSE)
- [{fmt}](https://github.com/fmtlib/fmt) licensed under the [LICENSE](https://github.com/fmtlib/fmt/blob/master/LICENSE)
- [cxxopts](https://github.com/jarro2783/cxxopts) licensed under the [MIT license](https://github.com/jarro2783/cxxopts/blob/master/LICENSE)
- [PipeWire](https://gitlab.freedesktop.org/pipewire/pipewire) licensed under the [LICENSE](https://gitlab.freedesktop.org/pipewire/pipewire/-/blob/master/LICENSE)
- [Ktor](https://github.com/ktorio/ktor) licensed under the [Apache-2.0 license](http://www.apache.org/licenses/LICENSE-2.0)
- [MaterialKolor](https://github.com/jordond/MaterialKolor) licensed under the [MIT license](https://github.com/jordond/MaterialKolor/blob/main/LICENSE)


## Sponsors

- [Mosklia](https://github.com/Mosklia)
- [YuHuanTin](https://github.com/yuhuantin)
