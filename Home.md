Welcome to the label-studio-converter wiki! This wiki page highlights the specific uses of this repository for AppMAIS.

## Table of Contents

This repository is used for importing pre-labeled images in the YOLO format into label studio. This is done in a few steps:

* [Using serve-data.py](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Using-serve%E2%80%90data.py-to-host-the-image-data-locally) to host the image data locally.
* [Converting yolo labels](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Converting-yolo-labels-to-label-studio-format) to label studio format for Segmentation models and for Detection models.
* [Cleaning the data](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Cleaning-the-data-and-importing-the-images-and-labels) and then importing the images and labels into label studio

## Setup

If you haven't accessed the label studio front end before, we host it on the lambda machine on port 8000. To access it, you have to use the `-L` flag with `ssh`.

```
ssh -L 8000:localhost:8000 <user>@<ip>
```

Which can be used multiple times if multiple ports are needed, such as if you needed port 3030 as well as 8000:

```
ssh -L 8000:localhost:8000 -L 3030:localhost:3030 <user>@<ip>
```

Below are the currently used ports for projects. If you want an export of all images from a specific project, then you must forward ALL of the ports listed (plus, ask around to make sure they're up to date.)

| Project                         | Used ports       |
|---------------------------------|------------------|
| Stripe Segmentation             | 3031, 3032, 3033 | 
| Drone and Worker Classification |                  | 
