## Cleaning the data

These steps assume both of the previous steps, [serving the data](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Using-serve%E2%80%90data.py-to-host-the-image-data-locally) and [converting the labels](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Converting-yolo-labels-to-label-studio-format), have been completed successfully.

Locate the `JSON` file output by the [converting the labels](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Converting-yolo-labels-to-label-studio-format) step. Also, make sure you know the port that the images are being served on following the [serving the data](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Using-serve%E2%80%90data.py-to-host-the-image-data-locally) step. Lastly, get the relative path from your root data directory to your images directory. (The relative path defaults to an empty string, to be used if `serve-data.py` is being run from the images directory).

Pass these three into the `local_storage_to_hosting.py` as so:

```
python3 local_storage_to_hosting.py -p <port> -ls <path to the label studio annotations file> -fp <relative path from the root data directory to the images directory>
```

Which outputs a new file, `{name of the label studio annotations file}_{port}.json` to the same directory as the file denoted by `-ls`.

For example, if you were cleaning the data from the json file output by [converting the labels](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Converting-yolo-labels-to-label-studio-format), `outputs/yolo_seg.json`, on port 3030 with `serve-data.py` being run in `~/data` and your images were in `~/data/yolo/images`, you would run this command:

```
python3 local_storage_to_hosting.py -p 3030 -ls outputs/yolo_seg.json -fp yolo/images
```

Which then creates an updated `json` file `yolo_seg_3030.json` in `outputs/`.

## Importing the images and labels

Download the `{name of the label studio annotations file}_{port}.json` file created by the above section. Then, open `localhost:8000` to open label studio and navigate to the desired project. Click 'import', and drag the `json` file into the box. Hit the 'import' button in the top right and the images will be added as tasks with their annotations. 

If the images won't load, first make sure the images are being served, as explained in ["Using serve-data.py to host the image data locally"](https://github.com/ASU-CS-Research/label-studio-converter/wiki/Using-serve%E2%80%90data.py-to-host-the-image-data-locally). Next, make sure the given port is forwarded through `ssh` correctly, using the `-L` flag. For example, if your images were hosted at port `3030`, then you would have to be sure to have at least one terminal where your connection to the server was made with the following command:

```
ssh -L 3030:localhost:3030 <user>@<ip>
```