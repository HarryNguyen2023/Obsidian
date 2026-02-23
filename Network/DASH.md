## I. Overview
- A video streaming over the Internet includes a sequence of images, being displayed at a constant rate `fps`, and each uncompressed, digitally encoded image consists of an array of pixels, each of which encoded into a number of bits to represent the luminance and the color.
- **An important characteristics of a video is that it can be compressed, thereby trading off video quality with bit-rate**.
	- Compressed video typically ranges from `100kbps` for low-quality video to over `3Mbps` for streaming high-definitions movies; `4K` streaming envision a bitrate of more than `10Mbps`.
	- Thus, the most important performance measure for streaming video is the average end-to-end throughput to the streaming application that is at least as large as the bit rate of the compressed video.
	- We can also use compression to create different version of the same video, each at a different quality level, and the user application may choose the desired version they can watch based on its available bandwidth.
- The first well-known streaming protocol can be considered to be [[HTTP]] streaming, in which a video is simply stored at an [[HTTP]] server as an ordinary file with a specific [[URL]].
	- When receives the [[HTTP]] request from the client, it would sends the video as quickly as the underlying network protocols and traffic conditions allows.
		- Once the number of bytes in the receives buffer of the client side is exceeded, it would begins playback-specifically, the streaming video application periodically grabs video frame from the client application buffer, decompress the frame and display them on the screen.
- The shortcomings of the [[HTTP]] streaming is that, all clients receives the same encoding video, despite of the large variations in the amount of bandwidth available between clients.
- Thus, a new protocol based on [[HTTP]] streaming has been invented as **Dynamic Adaptive Streaming over HTTP** ([[DASH]]), in which the video is encoded into several different versions, each of which having a different bit rate and different quality level.
## II. Operation
- In [[DASH]], the client will dynamically requests chunks of video segments of a few seconds in length.
- When the amount of available bandwidth is high, the client naturally, selects a low-rate version, which allows clients with different access rate to streams in video at different encoding rates.
	- Client with low-speed 3G connections can receive a low bit-rate version, and clients with fiber connection can receive a high-quality version.
	- [[DASH]] allows clients to adapt to the available bandwidth if the available end-to-end bandwidth changes during the session.
		- The available bandwidth of the [[DASH]] can be estimated via `(size of segment in bit / download time) * safety factor (0.8-0.9)`
		- [[DASH]] client may utilize the same technique to [[TCP]] congestion control technique.