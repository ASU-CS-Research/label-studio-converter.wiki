To convert the yolo labels to the label studio format, we use the script `label_studio_converter/yolo_import.py`.

The first option is the path to the YOLO data, `-i` that contains the following: 
```
--- images/
--- labels/
--- classes.txt
```
The next option is the type of the labels `-y`, which is currently `polygonlabels` for segmentation and `rectanglelabels` for detection. Defaults to `polygonlabels`.

The next option is the output filepath `-o`, which can be any name as long as it is not already a file and it ends with `.json`.

Lastly, the final option `-e` is the image extensions which is a comma separated list of file extensions, such as the default: `.jpg,.png,.jpeg`. 

Then, run the following command:

```
python3 -m label_studio_converter.yolo_import -i <input directory> -o <output file> -y <yolo label type> -e <image extensions string>
```

Or, to display a help message
```
python3 -m label_studio_converter.yolo_import -h
```
