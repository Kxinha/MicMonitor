## MicMonitor — microphone activity tray icon (Windows)

> This repository is archived. For a newer microphone indicator for Linux (KDE/PipeWire), see [MicWatch](https://github.com/Kxinha/MicWatch).

Monitors microphone input level and shows it as a tray icon on Windows. Useful in call centers, where you need to know at a glance whether your mic is muted. Works well together with MicMute for better feedback on mic state and noise.

## How it works ❓

Pick the microphone to monitor:

![Device picker](https://i.ibb.co/JjhhHNTq/image.png)
![Device picker](https://i.ibb.co/x42Dw1D/image.png)

Click OK and the program watches real microphone usage and shows a tray icon:

![Tray icon](https://i.ibb.co/bM74RFkT/image.png)

### Requirements

- Written in Java
- JDK 23 or newer (uses `javax.sound.sampled`)
