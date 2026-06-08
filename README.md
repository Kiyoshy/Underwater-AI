# Underwater AI

This repository provides code to stream video from an underwater drone and process it with AI to generate real-time descriptions. It is designed for underwater monitoring and exploration projects.


## Getting started

These instructions will help you set up and run the project on your local machine for development and testing with the underwater drone.


### Technical details

* [CPS 5 Underwater Drone](https://www.cpsdrone.com/cps-5-course/) or similar.

### System Overview

The diagram below shows how the project works and how data flows between components.

![](Uw_AI_flow.png)


### Required libraries

* [MediaMTX](https://mediamtx.org/)

* [FFmpeg](https://www.ffmpeg.org/)

* [Llama](https://github.com/ggml-org/llama.cpp)


### Running

Now you can download this repository.

First download the .ZIP, extract it in your device.

Connect the underwater drone to your laptop using an Ethernet cable and ensure both devices are powered on.

Open a Terminal or PowerShell window and run the following commands in order. The order is IMPORTANT.

* .\mediamtx.exe D:\UDP\Mediamtx_v1.18.1\mediamtx.yml

* ffmpeg -protocol_whitelist file,udp,rtp -i C:\temp\drone.sdp -c:v copy -f rtsp rtsp://localhost:8554/drone

* llama-server -hf ggml-org/SmolVLM-500M-Instruct-GGUF -ngl 99

Open the index.html file in your web browser. You can customize the prompt and adjust the interval between each description of what the camera sees. Then, click the Start button — you're ready to explore underwater.


### Experimental

The picture below shows the web interface and how it works.

![](Diver.png)


## Author

* **Kiyoshy Nakamura**
* **Martin Biche**


## License

This project is licensed under the GNU GPLv3 - see the [LICENSE](LICENSE) file for details.

