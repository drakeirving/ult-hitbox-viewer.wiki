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

Also make note if any of the moves you're working with use a frame speed multiplier (FSM) in their script. If so, see [Frame Speed Multiplier](#Frame-Speed-Multiplier) for how to handle that animation separately.

### Basic batch conversion

With the terminal open with the GIF folder as the working directory, run the following command:

#### Bash

```
for f in *; do ffmpeg -y -i "$f" -c:v libx264 -crf 17 -preset veryslow -pix_fmt yuv420p ../mp4/"${f%.*}".mp4; done
```

If successful, the `mp4` directory should now exist adjacent to the `gif` directory and contain working MP4 files.

### Cropping output

FFmpeg defaults to converting with a YUV444p pixel format, and to play on browsers well it must be converted to YUV420p, which is why the `-pix_fmt yuv420p` option is used. In order to do that, the GIF file's dimensions must be divisible by 2, so if the CrossMod output doesn't have an even width/height it must be cropped.

For example, in order to crop the width by 1 pixel, the video filter `-vf "crop=in_w-1:in_h:0:0"` is used below.

[FFmpeg documentation of `crop` filter](https://ffmpeg.org/ffmpeg-filters.html#crop)

```
for f in *; do ffmpeg -y -i "$f" -c:v libx264 -vf "crop=in_w-1:in_h:0:0" -crf 17 -preset veryslow -pix_fmt yuv420p ../mp4/"${f%.*}".mp4; done
```


### Frame Speed Multiplier

FSM modifies how quickly the game advances a particular move; a FSM of 0.5 means its script's "frames" and its associated animation last 0.5x the in-game time, which means it becomes twice as fast as normal in-game. Meanwhile a FSM of 2 in a move means its script's "frames" and its animation lasts 2x the in-game time, which means it becomes half as fast as normal.

Having a FSM in a move means the GIF output from CrossMod will not match frame-by-frame to the move's actual animation and hitboxes. Typically the FSM is only applied during part of the move as well, so you have to pay attention to what parts are actually being affected and how it will affect the move's frame data.

For example, Jigglypuff's bair sets `FSM=0.8` starting at `Frame=1` and ending at `Frame=10` (9 frames \* 0.8 = 7.2 real frames), then two frames later the hitbox comes out, which makes it active in-game frame 10 rather than 12. This means the in-game move is two frames faster than the CrossMod animation. So, specific frames had to be manually cut from the animation to keep it looking smooth while keeping the important parts frame-accurate to the game.

Here is an example of converting a single move (Back Air) with the select filter to keep all frames but frame 4 and 6, and then again with the crop filter also applied.

[FFmpeg documentation of `select` filter](https://ffmpeg.org/ffmpeg-filters.html#select_002c-aselect)

#### Bash

```
ffmpeg -y -i "Back Air.gif" -c:v libx264 -vf "select='1-eq(n\,4)-eq(n\,6)',setpts=N/FRAME_RATE/TB" -crf 17 -preset veryslow -pix_fmt yuv420p Back\ Air.mp4
ffmpeg -y -i "Back Air.gif" -c:v libx264 -vf "crop=in_w-1:in_h:0:0, select='1-eq(n\,4)-eq(n\,6)',setpts=N/FRAME_RATE/TB" -crf 17 -preset veryslow -pix_fmt yuv420p Back\ Air.mp4
```

### FSM > 1

For frame speed multipliers higher than 1, as you cannot simply generate new animation frames, the only approximation that seems reasonable is to interpolate a new frame between two adjacent frames. Similar to FSM < 1, the added interpolated frames would probably have to be chosen manually to keep the animation smooth-ish.

I haven't done this yet so no examples. Maybe there's a better method in CrossMod itself.
