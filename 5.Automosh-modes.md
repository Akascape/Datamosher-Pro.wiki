Lets understand automosh modes.

## Bloom:

This is one time duplication effect, also moshes the video normaly:

[Bloom Example](https://user-images.githubusercontent.com/89206401/174605963-561f67da-8905-4c5b-a409-728f7edbf132.mp4)

Here I used N frame(frame frequency=2)
and count frame(glitch size) to frame 70 which means it will bloom till 70th frame.
If n-frame is not used (N=1) then it will just do the normal mosh

![Screenshot 2022-06-20 181501](https://user-images.githubusercontent.com/89206401/174604479-4460941b-e4a9-42cd-b2fc-09d6fee65d66.png)

## Pulse (Experimental):

This mode is modified version of bloom that continuously does the duplication effect for each frame n times. Do not to put large values here. It creates a very long and slow video.

## Void:

If you just want the normal mosh then use this mode.
The kill frame size depends on the normal mosh.

[Normal mosh example](https://youtube.com/shorts/EppD9SCVPQM?feature=share)

Other effects like **invert, random, overlap and jiggle** are preset type modes, slightly vary from each other.
Note:
Always turn the keep first frame on if the video is short, or reduce the kill frame size.
Other conversion options like use imageio can also be used if you want the frame sequence method to convert the videos. (Will take very long to mosh)