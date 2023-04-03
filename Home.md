# VideoFetcher

This is a YouTube downloader created using yt-dlp (Python).

Settings are automatically saved in config.ini.

!!! If this software fails to start, delete config.ini and start again. !!!

## Note

that FFmpeg.exe and FFprobe.exe are used. You do not need to set environment variables, but it is recommended that you place them in the same location as the downloader.

Automatic updates are not available.

# Options

## General

### Output

> Select the working folder. Subfolders will be generated around that folder.

### Folder

> This option allows you to select which folders to generate. You can specify whether to generate the following floors

> You can choose whether or not to generate the following folders

> [selected folder]<br>
> 	&emsp;└─dl_videos<br>
> 	&emsp;&emsp;&emsp;&emsp;├─[uploader name]<br>
> 	&emsp;&emsp;&emsp;&emsp;└─Playlist<br>
> 	&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;└─[playlist title]<br>
> * DL FOLDER: Generates the "dl_videos" folder.
> * UPLOADER FOLDER: Generates the "[Uploader]" folder.
> * PLAYLIST FOLDER: Generates the "Playlist/[Playlist Title]" folder.

### Format

> Choose the file format to download. The top format is for audio only, and the bottom format is for video and audio.

> Support Fomat:

> Video:<br>
> * mp4
> * mkv
> * webm

> Audio:<br>
> * acc
> * flac
> * mp3
> * m4a
> * opus
> * vorbis
> * wav
> * webm

### NOTIFICATION
> Choose whether or not to display a notification when the download is complete. The notification has the following functions:

> * Play Button: Plays the downloaded file on the spot.
> * Open Folder Button: Opens the folder where the downloaded file is located.

## AUdio

### Metadata

> Choose whether or not to embed metadata when downloading audio only.

### Thumbnail

> Choose whether or not to embed the thumbnail when downloading audio only.

## Other

### Playlist

> Enables downloading entire playlists.

> * Since the program cannot automatically detect playlists, please enable this option only when downloading playlists.
> * Otherwise, an "NA" folder will be generated inside the "Playlist" folder, and the downloaded files will be saved in there.

### AUdio Only

> Downloads only the audio file.

>The format can be selected from the format option.

## Other Explanations

###  Input Box
> Paste the URL and press ENTER to start downloading.

### DND Support(Drag & Drop)
> The program supports drag and drop.

### Task Bar Tray Icon
>!!It is necessary to use the windows task scheduler etc. for complete automation!! 

### Auto Download
>Open config.ini and rewrite dl_latest to True, dl_channel url. If exit = True,Automatically close the app when the automatic download is finished. Enter the channel url in . At that time, please delete the original "Channel URL 1" and "Channel URL 2". That's an example input. Don't remove the brackets.

For bug reports and feedback, please visit the following GitHub page:

# GitHub

https://github.com/kurosiko