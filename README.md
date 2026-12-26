# Andrea Giarrizzo

I work on arcade emulation and light gun projects.

## Golfing Greats (Konami, 1991) in MAME

I'm working on two fixes for this game, both currently under review:

- **Ball lie detection** ([mamedev/mame#17181](https://github.com/mamedev/mame/pull/17181)): fixes wrong terrain readings, such as water being detected while the ball is on the green.
- **K053260 sound chip** ([mamedev/mame#17182](https://github.com/mamedev/mame/pull/17182)): fixes the missing music at the start of a hole.

Thanks to Jotego, whose [jtcores](https://github.com/jotego/jtcores) FPGA work was the reference for the ball lie fix.

## OpenCam

[Turn an ordinary webcam into an absolute pointer](https://github.com/ovosodo/OpenCam): a white border on screen + a homography = the point the camera aims at. A small Python library, with examples, to use in any project.

## OpenCam Border Lightgun

[Turn an ordinary webcam into a light gun](https://github.com/ovosodo/OpenCam-Border-Lightgun), using a white border on screen for absolute aiming. Windows, Python and OpenCV. Built on the OpenCam idea.
