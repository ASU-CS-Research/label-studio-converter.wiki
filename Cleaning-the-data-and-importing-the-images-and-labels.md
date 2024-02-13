## Cleaning the data

## Importing the images and labels

Download the `yolo_seg_{PORT}.json`file created by the above section. Then, open `localhost:8000` to open label studio and navigate to the desired project. Click 'import', and drag the `json` file into the box. Hit the 'import' button in the top right and the images will be added as tasks with their annotations. 

If the images won't load, first make sure the images are being served, as explained in ["Using serve-data.py to host the image data locally"](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Using-serve%E2%80%90data.py-to-host-the-image-data-locally). Next, make sure the given port is forwarded through `ssh` correctly, using the `-L` flag. For example, if your images were hosted at port `3030`, then you would have to be sure to have at least one terminal where your connection to the server was made with the following command:

```ssh -L 3030:localhost:3030 <user>@<ip>```