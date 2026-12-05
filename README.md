# Computer Vision for Tire Studding

**English** | [Русский](README.ru.md)

## The task

Locate the centers of stud holes in tire images so the studding machine can position its tool. The required positioning tolerance was ±1 mm.

## How it works

1. **Detect the holes.** The first YOLO model locates stud holes in the full image of the tire tread.
2. **Refine each center.** A second YOLO model works on a 256 × 256 pixel crop around each detection. The refined coordinates are mapped back to the original image.

The full image provides coverage, while the local crops preserve the detail needed to refine each position.

## Result

The vision system was put into operation on the studding machine. During commissioning, the vision component met the required ±1 mm positioning tolerance. The video shows the machine in operation; it is not a measurement report.

## Demo

22 seconds of the machine in operation:

https://github.com/user-attachments/assets/3f8dcd25-e2b8-4f58-ae2e-be6efe5d11ca

[Download the original video from GitHub (MP4, 6:29)](https://github.com/SergSof/tire-stud-hole-detection/releases/download/demo-v1/tire-studding-demo.mp4) · [Watch the full video on Google Drive](https://drive.google.com/file/d/1QT-qLi-baOU4Xo3MGja5Wmln1d57yQNn/view?usp=drivesdk)

![The tire-studding machine in operation](installation.jpg)

Sergei Kondratov
