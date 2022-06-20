After a successful installation, now you are ready to datamosh your videos.
First of all if your are an absolute beginner to datamoshing, then I will recommend to read this introduction part.

# INTRODUCTION
## What is Datamoshing?
Datamoshing is the process of manipulating the data of media files in order to achieve visual or auditory effects when the file is decoded. Specially popular in the glitch art community, this concept is there from a very long time.

It is recognised as a bug in media files due to some data/signal lost.
After people tried experimenting with videos with intentional corruption techniques, datamoshing became a quiet popular glitch effect. But this effect is not easy to achieve manually as video files are very complicated. 
People generally use avidemux, a video editor to datamosh though it is not meant for that. It was just a bug in a specific version that people uses to do data corruption. But now its time for some real datamoshing software.

## Terminology
Before proceeding, it is recommended to have some basic idea of some terms of a video file

### I-frames: 
The I-frame interval configures the number of partial frames (P-Frames) that occur between full frames (I-Frames) in the video stream.
For example, in a scene where a
door opens and a person walks through, only the movements of the door and the person are stored by the video encoder. The stationary
background that occurs in the previous partial frames is not encoded, because no changes occurred in that part of the scene. The stationary
background is only encoded in the full frames. Partial frames improve video compression rates by reducing the size of the video.  

### P-frames:
A P‑frame ('Predicted picture') holds only the changes in the image from the previous frame. For example, in a scene where a car moves across a stationary background, only the car's movements need to be encoded. The encoder does not need to store the unchanging background pixels in the P‑frame, thus saving space. P‑frames are also known as delta‑frames.

### B-frames:
A B‑frame ('Bi-predictive picture') saves even more space by using differences between the current frame and both the preceding and following frames to specify its content.

### Video codec:
The term ‘codec’ is short for ‘code-decode’. In relation to video, a codec encodes (compresses) video for storage or live transmission, then decodes (decompresses) the video for viewing, by reversing the encode process. 
A codec processes raw digital video and stores it in a stream of bytes. 

### Video container:
A video container is also known as a video wrapper or video format. Containers are often referred to as their file extension name, such as ‘.mov’ or ‘.mp4’. They ‘contain’ the data from several elements that make up a video file, including the video codec data. In addition, they contain audio codec data, metadata and other ancillary data, such as closed captions. 

This will be enough for basic understanding, you can do your own research.
