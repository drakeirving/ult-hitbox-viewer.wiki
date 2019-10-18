# Video Conversion

CrossMod renders animations as GIF files, but in order to have navigable playback the app uses MP4 video files, so they need to be converted.

## Requirements

If you want to convert the gif files to MP4 yourself, you will need [FFmpeg](https://www.ffmpeg.org/).

You will have to use a command line / terminal to use this and convert the files.

## Converting

You want to have all of your GIF files in a `gif` folder in the character's `video` directory; e.g.

```
Jigglypuff/
├─ video/
│  └─ gif/
│     ├─ Jab 1.gif
│     └─ ...
└─ moveset.json
```

Make sure the GIF file dimensions are divisible by 2. If not, see [cropping output](#Cropping-output) for how to modify your command.

### Basic batch conversion

With the terminal open with the GIF folder as the working directory, run the following command:

#### Bash

```
for f in *; do ffmpeg -y -i "$f" -r 20 -c:v libx264 -vf "setpts=FRAME_RATE/20*PTS" -crf 15 -preset veryslow -pix_fmt yuv420p ../mp4/"${f%.*}".mp4; done
```

If successful, the `mp4` directory should now exist adjacent to the `gif` directory and contain working MP4 files.

### Cropping output

FFmpeg defaults to converting with a YUV444p pixel format, and to play on browsers well it must be converted to YUV420p, which is why the `-pix_fmt yuv420p` option is used. In order to do that, the GIF file's dimensions must be divisible by 2, so if the CrossMod output doesn't have an even width/height it must be cropped.

For example, in order to crop the width by 1 pixel, the video filter `-vf "crop=in_w-1:in_h:0:0"` is used below.

[FFmpeg documentation of `crop` filter](https://ffmpeg.org/ffmpeg-filters.html#crop)

```
for f in *; do ffmpeg -y -i "$f" -r 20 -c:v libx264 -vf "crop=in_w-1:in_h:0:0, setpts=FRAME_RATE/20*PTS" -crf 15 -preset veryslow -pix_fmt yuv420p ../mp4/"${f%.*}".mp4; done
```


### Frame Rate

Although already accounted for in the commands above, it's worth mentioning that the app would not sync the clips correctly if they are not playing at 20 FPS. For source clips that are not playing at 20 FPS, the `-r` option and the `setpts` video filter is used to adjust the output to be 20 FPS.
