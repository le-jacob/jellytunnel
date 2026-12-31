# jellytunnel
An abandoned script of mine to download Youtube videos from select channels for use primarily with Jellyfin servers (or almost any media server)

# How to use
1. Install yt-dlp and ytfetcher via pip
2. Check the configuration inside the file itself. It allows customizing how many recent videos from each channel should be downloaded, what channels users see, how old videos have to be to get deleted, resolution of videos, download speed, etc.
3. Make the script run before your media server.
4. Set up folders in the media server. Each user could have their own channel, or it can be unified into one. Make sure the media server checks the files inside the folders after startup.

# Issues
HTTP Error 403 can sometimes happen. Dont expect this script to work all the time.
