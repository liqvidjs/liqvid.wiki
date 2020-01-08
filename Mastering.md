# Mastering

1. Remove Editor plugin.
2. Change scripts from development to production
2. Make sure that mouseUp events are appropriately intercepted.
3. Ensure that media files are available as both webm and mp4:
    
`ffmpeg -i name.webm name.mp4`

4. Join audio audio files into a single file---this is necessary due to the [Web Autoplay Policy](https://developer.mozilla.org/en-US/docs/Web/Media/Autoplay_guide#The_play()_method)

https://trac.ffmpeg.org/wiki/Concatenate#demuxer

**Warning** The browser AudioRecorder may not encode the duration of the recording, which will screw up joining. To fix this, do

`ffmpeg -i name.webm -c copy out.webm; mv out.webm name.webm`

4. Generate thumbnails for the video using the [browser extension](https://github.com/ysulyma/re-thumbs-extension)
6. Make sure there is CSS to load custom fonts etc.
