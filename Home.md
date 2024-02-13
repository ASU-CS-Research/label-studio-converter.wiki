Welcome to the label-studio-converter wiki! This wiki page highlights the specific uses of this repository for AppMAIS.

Specifically, this is used for importing pre-labeled images in the YOLO format into label studio. This is done in just a few steps:

* Using serve-data.py to host the image data locally.
* Converting yolo labels to label studio format for Segmentation models and for Detection models.
* Cleaning the data (Needed to remove the `@` symbols from the links and replacing them with `%40`).
* Downloading the `JSON` file output and then importing the file into Label studio


