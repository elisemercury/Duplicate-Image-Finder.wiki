## What is difPy?

DifPy searches for images in **one or two different folders**, including their **sub folders**, compares the images it found and checks whether these are duplicates. 

DifPy does not compare images based on their hashes. It compares them based on their **tensors** i. e. the image content - this allows difPy to not only search for duplicate images, but also for **similar** images!

## How to install difPy?

You can install difPy using the Python pip installer.

```python
pip install difPy
```
## Using difPy
### I. Search within one folder
Use the following function to make difPy search for duplicates in one specified folder:

```python
from difPy import dif
search = dif("C:/Path/to/Folder/")
``` 
### II. Search between two folders
To search for duplicates within two folders:

```python
from difPy import dif
search = dif("C:/Path/to/Folder_A/", "C:/Path/to/Folder_B/")
``` 
Folder paths must be specified as a Python string.

## Output
DifPy gives various types of output that you may use depending on your use case:

### I. Duplicate/similar images

A **dictionary** of duplicates/similar images that were found: 

```python
search.result

> Output:
{"image1" : {"location" : "C:/Path/to/Image/image1.jpg"},
             "duplicates" : ["C:/Path/to/Image/duplicate_image1.jpg",
                             "C:/Path/to/Image/duplicate_image2.jpg"]},
...
}
``` 
### II. Lower quality images

A **list** of duplicates/similar images that have the **lowest quality:** 

```python
search.lower_quality

> Output:
["C:/Path/to/Image/duplicate_image1.jpg", 
 "C:/Path/to/Image/duplicate_image2.jpg", ...]
``` 
### III. Process statistics

A **dictionary** with statistics on the completed process:

```python
search.stats

> Output:
{"directory_1" : "C:/Path/to/Folder_A/",
 "directory_2" : "C:/Path/to/Folder_B/",
 "duration" : {"start_date": "2022-06-13",
               "start_time" : "14:44:19",
               "end_date" : "2022-06-13",
               "end_time" : "14:44:38",
               "seconds_elapsed" : 18.6113},
 "similarity_grade" : "normal",
 "similarity_mse" : 200,
 "total_images_searched" : 1032,
 "total_dupl_sim_found" : 1024}
``` 

:bell: Since [version v2.4](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v2.4), the `.stats` tag `"total_images_found"` has been changed to `"total_dupl_sim_found"`.

## CLI Usage
The output of difPy is then written to files that are saved in the working directory. "xxx" is a unique identifier for the difPy process:

```python
python dif.py -A "C:/Path/to/Folder_A/"

python dif.py -A "C:/Path/to/Folder_A/" -B "C:/Path/to/Folder_B/"
```
It supports the following arguments:

```python
dif.py [-h] -A DIRECTORY_A [-B [DIRECTORY_B]] [-Z [OUTPUT_DIRECTORY]] [-s [{low,normal,high}]] 
       [-px [PX_SIZE]] [-p [{True,False}]] [-o [{True,False}]] [-so [{True,False}]] 
       [-d [{True,False}]] [-D [{True,False}]]
```

| | Parameter | | Parameter |
| :---: | ------ | :---: | ------ | 
| `-A` | directory_A | `-p` | `show_progress` |
| `-B` | directory_B | `-o` | `show_output` |
| `-Z` | output_directory | `-so` | `sort_output` |
| `-s` | similarity | `-d` | `delete` |
| `-px` | px_size | `-D` | `silent_del` |

The output of difPy is then written to files and saved in the working directory by default, or to the folder specified in the `-Z / -output_directory` parameter. The "xxx" in the filename is a unique timestamp:

```python
difPy_results_xxx.json
difPy_lower_quality_xxx.txt
difPy_stats_xxx.json
```

## Additional Parameters
DifPy has the following optional parameters:

```python
dif(directory_A, directory_B, similarity="normal", px_size=50, 
    show_progress=True, show_output=False, sort_output=False, delete=False, silent_del=False)
```

| Parameter | Type | Default Value | Other Values |
| ------ | :---: | :---: | ------ | 
| similarity | `str` | `'normal'` | `high`, `low` |
| px_size | `int`, `float` | `50` | any int or float (not recommended to change default) |
| show_progress| `bool` | `True` | `False` |
| show_output | `bool` | `False` | `True` |
| sort_output | `bool` | `False` | `True` |
| delete | `bool` | `False` | `True` (use with care, cannot be undone) |
| silent_del | `bool` | `False` | `True` (use with care, cannot be undone) |

:bell: Since [version v2.4.1](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v2.4.1), the parameter `show_progress` has been changed to default `True`.

### similarity (str)

Depending on which use-case you want to apply difPy for, the granularity for the classification of the images can be adjusted.

DifPy can f. e. search for exact matching duplicate images, or images that look similar, but are not necessarily duplicates.

``"normal"`` = (recommended, default) searches for duplicates (with a certain tolerance)

``"high"`` = searches for duplicate images with extreme precision, f. e. for use with images that contain a lot of text     

``"low"`` = searches for similar images

### px_size (int)

! Recommended not to change default value

Absolute size in pixels (width x height) of the images before being compared.
The higher the px_size, the more computational ressources and time required. 

### show_progress (bool)

Per default, difPy will set this parameter to ``True``, so that you can see where your lengthy processing is. Change this value to ``False`` to disable the progress bar.

```False```= (default) no progress bar is shown

```True``` = outputs a progress bar

### show_output (bool)

Per default, difPy will output only the filename of the duplicate images it found. If you want the duplicate images to be shown in the console output, change this value to ``True``.

```False```= (default) outputs filename of the duplicate/similar images found

```True``` = outputs a sample and the filename
   
### sort_output (bool)

Per default, difPy will output the filenames of the duplicate images within a dictionary by the order in which they were found. If you want the duplicate images to be ordered alphabetically then set sort_output to `true`.

```False```= (default) output filenames of the duplicate/similar images by order they were found 

```True``` = outputs filesnames of duplicate/similar images in alphabetic order

### delete (bool)

! Please use with care, as this cannot be undone

When set to ``True``, the lower resolution duplicate images that were found by difPy are deleted from the folder. Lower resolution is assumed, when the file size of a file is lower than than its duplicates'. Asks for user confirmation before deleting the images. To skip the user confirmation, set silent_del to ```True```.  
                           
### silent_del (bool)

! Please use with care, as this cannot be undone

When set to ``True``, the user confirmation is skipped and the lower resolution duplicate images that were found by difPy are automatically deleted from the folder. 