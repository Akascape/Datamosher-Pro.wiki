There are 3 categories of mode available in Datamosher-Pro:
## Automosh (Tomato modes)

These modes are automatic and react based on the video, specially good for transitions and that trendy datamosh effect.
The early development of datamosher pro was started with a script called tomato.py. This script contains effects like bloom, overlap, reverse, invert, void, jiggle and pulse. These modes take a little time to render because of conversions. 
If your video has less or weird vector motion then you may not get any results. The solution in that case is to change the kill frame size to a lower value like 0.4 or 0.3. Kill frame value is between 0 to 1.

## Original Modes

This is the second part of the development where I implemented ffmpeg stuff and a special glitch module called pymosh. I did my research on original datamoshing and made some effects like classic, glide, sort, echo and repeat (they are pretty easy to use). These effects generally do the i frame and p frame operations that we used to do in avidemux. The classic mode is the most used original effect.

## FFglitch Modes

Ffgitch is a super glitching tool (command line based). It is used in the backend of datamosher-pro and it can do lots of glitchy stuff.
Modes like fluid and stretch are example of average motion and simple motion.
There are lots of ffglitch modes like buffer, zoom, shuffle, rise, slice, delay and many more.
Visit [FFglitch.org](https://ffglitch.org/) for more details.