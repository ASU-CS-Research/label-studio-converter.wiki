## Cleaning the data

These steps assume both of the previous steps, [serving the data](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Using-serve%E2%80%90data.py-to-host-the-image-data-locally) and [converting the labels](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Converting-yolo-labels-to-label-studio-format), have been completed successfully.

Locate the `yolo_{detect_or_seg}.json` file output by the [converting the labels](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Converting-yolo-labels-to-label-studio-format) step, most likely in `outputs/`. Also, make sure you know the port that the images are being served on following the [serving the data](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Using-serve%E2%80%90data.py-to-host-the-image-data-locally) step. Pass these two into the `local_storage_to_hosting.py` as so:

```
python3 local_storage_to_hosting.py -p <port> -f <path to the label studio annotations file>
```

Which outputs a new file, `yolo_{detect_or_seg}_{port}` to the same directory as the file denoted by `-f`.

## Importing the images and labels

Download the `yolo_{detect_or_seg}_{PORT}.json`file created by the above section. Then, open `localhost:8000` to open label studio and navigate to the desired project. Click 'import', and drag the `json` file into the box. Hit the 'import' button in the top right and the images will be added as tasks with their annotations. 

If the images won't load, first make sure the images are being served, as explained in ["Using serve-data.py to host the image data locally"](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Using-serve%E2%80%90data.py-to-host-the-image-data-locally). Next, make sure the given port is forwarded through `ssh` correctly, using the `-L` flag. For example, if your images were hosted at port `3030`, then you would have to be sure to have at least one terminal where your connection to the server was made with the following command:

```
ssh -L 3030:localhost:3030 <user>@<ip>
```