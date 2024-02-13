## Segmentation Models

Make sure you know the path to the YOLO data, that contains the following: 
```
--- images/
--- labels/
--- classes.txt
```
As well as knowing the type of the labels, which is currently 'polygonlabels' for segmentation and 'rectanglelabels' for detection. The last two options necessary are the output filepath, which can be any name as long as it is not already a file and it ends with `.json`, as well as the image extensions which is a comma separated list of extensions like `".jpg,.png,.jpeg"`. Then, run the following command:

```
python3 -m label_studio_converter.yolo_import -i <input directory> -o <output file> -y <yolo label type> -e <image extensions string>
```

Or, to display a help message
```
python3 -m label_studio_converter.yolo_import -h
```

## Detection Models

(((Haven't done it yet, but will do soon!)))