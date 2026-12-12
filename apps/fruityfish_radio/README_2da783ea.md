# FruityMusic

The music player Rockstar should've made... An app for FruitBasket, for GTA VI (jailbroken PS5).

- Control the radio from the in-game phone (along with a home screen widget!)
- Plays the radio on your TV, the DualSense speaker, or both!
- Connect your Jellyfin and/or Plex servers, and add local music over FTP/USB! (more remote sources soon)
- Radio on foot without the Headphones item (with a toggle to turn the headphone muffle on or off)
- Controller delay for Bluetooth compensation etc.
- Separate volume control & output settings for on foot and in vehicles
- FruityMusic gets its own station on the radio wheel for your custom music (shows your album art & metadata)

## How to use

1. Install the latest FruitBasket.
2. Install FruityMusic from Get Apps in FruitBasket. Or send install-fruitymusic.elf from Releases to port 9021 if you'd rather keep your PS5 offline.
3. In the phone app, go to Library > Music sources > Sign in & manage. For local files, put MP3, FLAC, WAV or Ogg in /data/fruitymusic/music/ or a music/ folder on a USB drive.
4. Tune the radio to FruityMusic, or press Play on the phone. With the radio wheel open, R2 / L2 skip and L3 shuffles.

The radio joins about a minute after the game starts.

## Build

Needs the PS5 payload SDK and Python 3 (numpy, Pillow).

## Credits

- Based on mastersword64's GTA6-FM radio research, which is also where the USB drive idea comes from
- Made by Nick's Works (me!)

Not affiliated with Jellyfin, Plex or Rockstar Games. GPL-3.0. src/third_party/ is public domain / MIT (stb_image, stb_vorbis, dr_mp3, dr_flac, dr_wav).
