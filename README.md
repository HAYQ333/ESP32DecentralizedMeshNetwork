# ESP32 Decentralized Mesh Network

A C++ firmware prototype for sending text between ESP32 nodes through a mesh. The same program runs on each node.

## What the prototype does

- Takes a line of text from the serial console and broadcasts it through painlessMesh.
- Prints the sender's node ID and message when another node receives it.
- Logs new peer connections. The serial console runs at 115200 baud.

## Code and project status

The firmware is in [`mine.cpp`](mine.cpp). It uses the ESP32 Arduino environment and the painlessMesh library. The repository contains the prototype source. A documented hardware run is still pending, including a test that checks whether a message can travel through an intermediate node.

[Project notes in my portfolio](https://hayk-qaramyan-work.cappedcrow16.chatgpt.site/en/work/mesh.html) · [Հայերեն](https://hayk-qaramyan-work.cappedcrow16.chatgpt.site/work/mesh.html)  
The portfolio requires authorized ChatGPT access.
