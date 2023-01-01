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

_DifPy supports most major image formats, but since it makes use of the opencv library for image decoding, the supported formats are restricted to the ones listed in the [opencv documentation](https://vovkos.github.io/doxyrest-showcase/opencv/sphinx_rtd_theme/group_imgcodecs.html#:~:text=Currently%2C%20the%20following%20file%20formats%20are%20supported%3A)._

## Output
DifPy gives various types of output that you may use depending on your use case:

### I. Duplicate/similar images

A **dictionary** of duplicates/similar images that were found, where the keys are a **unique id** for each image file:

```python
search.result

> Output:
{20220819171549 : {"filename" : "image1.jpg",
                   "location" : "C:/Path/to/Image/image1.jpg"},
                   "duplicates" : ["C:/Path/to/Image/duplicate_image1.jpg",
                                   "C:/Path/to/Image/duplicate_image2.jpg"]},
...
}
``` 

:bell: Since [version v2.4.2](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v2.4.2), the keys of `.result` have a unique id for each image, and an entry for the filename has been added in the nested dictionary under the `filename` key.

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
 "recursive" : True,
 "similarity_grade" : "normal",
 "similarity_mse" : 200,
 "total_files_searched" : 1032,
 "total_dupl_sim_found" : 1024}
``` 

:bell: Since [version v2.4.2](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v2.4.2), the `.stats` tag `"total_images_searched"` has been changed to `"total_files_searched"`.

:bell: Since [version v2.4](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v2.4), the `.stats` tag `"total_images_found"` has been changed to `"total_dupl_sim_found"`.

## CLI Usage
You can make use of difPy through the CLI interface by using the following commands:

```python
python dif.py -A "C:/Path/to/Folder_A/"

python dif.py -A "C:/Path/to/Folder_A/" -B "C:/Path/to/Folder_B/"
```
It supports the following arguments:

```python
dif.py [-h] -A DIRECTORY_A [-B [DIRECTORY_B]] [-Z [OUTPUT_DIRECTORY]] 
       [-r [{True,False}]] [-s [{low,normal,high,int}]] [-px [PX_SIZE]] 
       [-p [{True,False}]] [-o [{True,False}]]
       [-d [{True,False}]] [-D [{True,False}]]
```

| | Parameter | | Parameter |
| :---: | ------ | :---: | ------ | 
| `-A` | directory_A | `-px` | px_size |  
| `-B` | directory_B | `-p` | `show_progress` |
| `-Z` | output_directory | `-o` | `show_output` |
| `-r`| recursive | `-d` | `delete` |
| `-s` | similarity | `-D` | `silent_del` |


The output of difPy is then written to files and saved in the working directory by default, or to the folder specified in the `-Z / -output_directory` parameter. The "xxx" in the filename is a unique timestamp:

```python
difPy_results_xxx.json
difPy_lower_quality_xxx.txt
difPy_stats_xxx.json
```

## Additional Parameters
DifPy has the following optional parameters:

```python
dif(directory_A, directory_B, recursive=True, similarity="normal", px_size=50, 
    show_progress=True, show_output=False, delete=False, silent_del=False)
```

| Parameter | Type | Default Value | Other Values |
| ------ | :---: | :---: | ------ | 
| recursive | `bool` | `True`| `False`|
| similarity | `str, int` | `'normal'` | `high`, `low`, any int |
| px_size | `int`, `float` | `50` | any int or float (not recommended to change default) |
| show_progress| `bool` | `True` | `False` |
| show_output | `bool` | `False` | `True` |
| delete | `bool` | `False` | `True` (use with care, cannot be undone) |
| silent_del | `bool` | `False` | `True` (use with care, cannot be undone) |

:bell: Since [version v2.4.2](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v2.4.2), the `sort_output` parameter has been deprecated.

:bell: Since [version v2.4.1](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v2.4.1), the parameter `show_progress` has been changed to default `True`.

### recursive (bool)

Per default, difPy will search for duplicate images also in subfolders. If set to ``False``, subfolders will not be scanned. 

```True```= (default) searches through subfolders in the directory paths

```False``` = doesn't search through subfolders in the directory paths

### similarity (str, int)

Depending on which use-case you want to apply difPy for, the granularity for the classification of the images can be adjusted.

DifPy can f. e. search for exact matching duplicate images, or images that look similar, but are not necessarily duplicates.

``"normal"`` = (recommended, default) searches for duplicates (with a certain tolerance). MSE threshold is set to 200.

``"high"`` = searches for duplicate images with extreme precision, f. e. for use with images that contain a lot of details, like text. MSE threshold is set to 0.1.

``"low"`` = searches for similar images. MSE threshold is set to 1000.

:bell: Since [version v2.4.2](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v2.4.2), you can adjust the classification threshold and set the MSE value manually by setting `similarity` to any integer.

### px_size (int)

! Recommended not to change default value

Absolute size in pixels (width x height) of the images before being compared.
The higher the px_size, the more computational resources and time required. The lower, the more imprecise the comparison process gets.

### show_progress (bool)

Per default, difPy will set this parameter to ``True``, so that you can see where your lengthy processing is. Change this value to ``False`` to disable the progress bar.

```True``` = (default) outputs a progress bar

```False```= no progress bar is shown

### show_output (bool)

Per default, difPy will output only the filename of the duplicate images it found. If you want the duplicate images to be shown in the console output, change this value to ``True``.

```False```= (default) outputs filename of the duplicate/similar images found

```True``` = outputs a sample and the filename
   
### sort_output (bool)

:bell: Since [version v2.4.2](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v2.4.2), the `sort_output` parameter has been deprecated.

### delete (bool)

! Please use with care, as this cannot be undone

When set to ``True``, the lower resolution duplicate images that were found by difPy are deleted from the folder. Lower resolution is assumed, when the file size of a file is lower than than its duplicates'. Asks for user confirmation before deleting the images. To skip the user confirmation, set silent_del to ```True```.  
                           
### silent_del (bool)

! Please use with care, as this cannot be undone

When set to ``True``, the user confirmation is skipped and the lower resolution duplicate images that were found by difPy are automatically deleted from the folder. 