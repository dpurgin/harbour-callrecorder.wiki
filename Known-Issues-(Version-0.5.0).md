###Playback slider stucks or shows irrelevant time codes

This is often caused by playing back a recording with sample rate other than 44.1 kHz or 32 kHz. It's suspected that underlying gstreamer engine may screw durations or not be able to play short recordings (up to 10 sec). **Nevertheless, the recordings are not corrupted and can be played back on a desktop computer**.
