## What is difPy?
![PyPIv](https://img.shields.io/pypi/v/difPy)

DifPy is a Python package that searches for images in **one or more different folders**, including their **sub folders**, compares the images it found and checks whether these are duplicate or similar images. 

DifPy does not compare images based on their hashes. It compares them based on their **tensors** i. e. the image content - this allows difPy to not only search for duplicate images, but also for **similar** images!

> **difPy v3.0 has major performance improvements, new features and bug fixes**. For documentation on previous v2.4.5, please check the [difPy Usage Documentation revision history](https://github.com/elisemercury/Duplicate-Image-Finder/wiki/difPy-Usage-Documentation/1c290e2a874ce4a5b5d2929ca58576af4f56a0b7).

## How to install difPy?

You can install difPy using the Python pip installer.

```python
pip install difPy
```

## Using difPy

### I. Single Folder Search
Search for duplicates images in a specified folder:

```python
from difPy import dif
search = dif("C:/Path/to/Folder/")
``` 

### II. Multi-Folder Search

:new: **[difPy v3.0](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v3.0.1)** now supports comparison of more than 2 folders simultaneously. DifPy will compare the **union** of all files within the specified folders.

To search for duplicates within multiple folders, add as many folders as desired:

```python
from difPy import dif
search = dif("C:/Path/to/Folder_A/", "C:/Path/to/Folder_B/", "C:/Path/to/Folder_C/", ...)
``` 
... or add a `list` of folders:

```python
from difPy import dif
search = dif(["C:/Path/to/Folder_A/", "C:/Path/to/Folder_B/", "C:/Path/to/Folder_C/", ... ])
``` 
Folder paths must be specified as either standalone Python strings, or within a Python list. 

By default, difPy leverages its [Fast Search Algorithm (FSA)](https://github.com/elisemercury/Duplicate-Image-Finder/wiki/difPy-Usage-Documentation#fast_search-bool).

_DifPy supports most major image formats, but since it makes use of the Pillow library for image decoding, the supported formats are restricted to the ones listed in the [Pillow documentation](https://pillow.readthedocs.io/en/stable/handbook/image-file-formats.html)._

## Output
DifPy returns various types of output that you may use depending on your use case:

### I. Matched Images

A **JSON formatted collection** of duplicates/similar images (i. e. **match groups**) that were found, where the keys are a **randomly generated unique id** for each image file:

```python
search.result

> Output:
{20220819171549 : {"location" : "C:/Path/to/Image/image1.jpg",
                   "matches" : {30270813251529 : "location": "C:/Path/to/Image/matched_image1.jpg",
                                                 "mse": 0.0},
                               {72214282557852 : "location": "C:/Path/to/Image/matched_image2.jpg",
                                                 "mse": 0.0},
                   ... }
 ...
}
``` 

:new: **[difPy v3.0](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v3.0.1)** now has an improved `search.result` output structure and includes the MSE for each matched image.

### II. Lower Quality Images

A **list** of duplicates/similar images that have the **lowest quality** among match groups: 

```python
search.lower_quality

> Output:
["C:/Path/to/Image/duplicate_image1.jpg", 
 "C:/Path/to/Image/duplicate_image2.jpg", ...]
``` 

To find the lower quality images, difPy compares all image file sizes within a match group and selects all images that have lowest image file size among the group. 

### III. Process Statistics

A **JSON formatted collection** with statistics on the completed difPy process:

```python
search.stats

> Output:
{"directory" : ("C:/Path/to/Folder_A/", "C:/Path/to/Folder_B/", ... ),
 "duration" : {"start_date": "2023-02-15",
               "start_time" : "18:44:19",
               "end_date" : "2023-02-15",
               "end_time" : "18:44:38",
               "seconds_elapsed" : 18.6113},
 "fast_search": True,
 "recursive" : True,
 "match_mse" : 200,
 "files_searched" : 1032,
 "matches_found" : 852,
 "invalid_files" : 4}
``` 
:new: **[difPy v3.0](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v3.0.1)** now outputs the count of **invalid files** in the target directory that could not be processed as images, as well as information on whether the `fast_search` algorithm was used.

## CLI Usage
You can make use of difPy through a CLI interface by using the following commands:

```python
python dif.py -D "C:/Path/to/Folder/"

python dif.py -D "C:/Path/to/Folder_A/" "C:/Path/to/Folder_B/" "C:/Path/to/Folder_C/"
```
It supports the following arguments:

```python
dif.py [-h] -D DIRECTORY [-Z [OUTPUT_DIRECTORY]] [-f [FAST_SEARCH]]
       [-r [{True,False}]] [-s [{low,normal,high,int}]] [-px [PX_SIZE]] 
       [-p [{True,False}]] [-o [{True,False}]]
       [-d [{True,False}]] [-sd [{True,False}]]
```

:new: **[difPy v3.0](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v3.0.1)** has adjusted CLI parameters: `directory` changed to `-D` and `silend_del` to `-sd`.


| | Parameter | | Parameter |
| :---: | ------ | :---: | ------ | 
| `-D` | directory | `-px` | px_size |  
| `-Z` | output_directory | `-p` | show_progress |
| `-f`| fast_search | `-o` | show_output |
| `-r`| recursive | `-d` | delete |
| `-s` | similarity |  `-sd` | silent_del |

When running from the CLI, the output of difPy is  written to files and saved in the working directory by default. To change the default output directory, specify the `-Z / -output_directory` parameter. The "xxx" in the output filenames is a unique timestamp:

```python
difPy_results_xxx.json
difPy_lower_quality_xxx.csv
difPy_stats_xxx.json
```

## Additional Parameters
DifPy supports the following parameters:

```python
dif(*directory, fast_search=True, recursive=True, similarity="normal", px_size=50, 
    show_progress=True, show_output=False, delete=False, silent_del=False)
```

| Parameter | Type | Default Value | Other Values |
| ------ | :---: | :---: | ------ | 
| directory | `str`, `list` | | |
| fast_search | `bool` | `True` | `False` |
| recursive | `bool` | `True`| `False`|
| similarity | `str`, `int` | `'normal'` | `high`, `low`, any int |
| px_size | `int`, `float` | `50` | any int or float (not recommended to change default) |
| show_progress| `bool` | `True` | `False` |
| show_output | `bool` | `False` | `True` |
| delete | `bool` | `False` | `True` (use with care, cannot be undone) |
| silent_del | `bool` | `False` | `True` (use with care, cannot be undone) |

### fast_search (bool)

:new: **[difPy v3.0](https://github.com/elisemercury/Duplicate-Image-Finder/releases/tag/v3.0.1)** now supports a new **[Fast Search Algorithm (FSA)](https://github.com/elisemercury/Duplicate-Image-Finder/wiki/difPy-Usage-Documentation#fast-search-algorithm-fsa)**.

By default, when searching for duplicates, difPy will run the comparison process by using its **[Fast Search Algorithm (FSA)](https://github.com/elisemercury/Duplicate-Image-Finder/wiki/difPy-Usage-Documentation#fast-search-algorithm-fsa)**. This algorithm can provide significant performance increases and time complexity reduction.

FSA can only be leveraged when searching for duplicates, not for similar images. Therefore, it will only be enabled if the `similarity` parameter is set to "high", "normal" or if it is <= 200. Even if `fast_search` is set to `True`, as long as the `similarity` parameter does not comply with the above requirements, FSA will be disabled by difPy, as it might otherwise lead to inaccurate results. Please refer to [FSA Best Practices](https://github.com/elisemercury/Duplicate-Image-Finder/wiki/difPy-Usage-Documentation#fsa-best-practices) for recommendations on how to best leverage FSA.

```True```= (default) uses difPy's **[Fast Search Algorithm (FSA)](https://github.com/elisemercury/Duplicate-Image-Finder/wiki/difPy-Usage-Documentation#fast-search-algorithm-fsa)**

```False```= uses difPy's regular search algorithm

### recursive (bool)

By default, difPy will search for duplicate images within the subfolders of the directory specified in the `directory` parameter. If set to ``False``, subfolders will not be scanned. 

```True```= (default) searches through subfolders in the directory paths

```False``` = doesn't search through subfolders in the directory paths

### similarity (str, int)

Depending on which use case you want to apply difPy for, the granularity for the classification of the images can be adjusted.

DifPy can f. e. search for exact matching **duplicate** images, or search for images that are **similar**, but are not necessarily duplicates.

``"normal"`` = (recommended, default) searches for duplicates (with a certain tolerance). MSE threshold is set to 200.

``"high"`` = searches for duplicate images with extreme precision, f. e. for use with images that contain a lot of details, like f. e. text. MSE threshold is set to 0.1.

``"low"`` = searches for similar images. MSE threshold is set to 1000.

The match MSE threshold and be adjusted manually by setting `similarity` parmeter to any integer. DifPy will then search for images that match an MSE threshold equal to or lower than the one specified.

### px_size (int)

! Recommended not to change default value

Absolute size in pixels (width x height) of the images before being compared.
The higher the `px_size`, the more computational resources and time required for difPy to compare the images. The lower the `px_size`, the faster, but the more imprecise the comparison process gets.

### show_progress (bool)

By default, this parameter is set to ``True`` and difPy will show a progress bar of the running process. Change this value to ``False`` to disable it.

```True``` = (default) shows a progress bar

```False```= no progress bar is shown

### show_output (bool)

By default, difPy will output data as described under section [output](https://github.com/elisemercury/Duplicate-Image-Finder/wiki/difPy-Usage-Documentation#output). To display the matched images in the console output, change this value to ``True``.

```False```= (default) output as in section [output](https://github.com/elisemercury/Duplicate-Image-Finder/wiki/difPy-Usage-Documentation#output)

```True``` = displays the matched images and their filename in the console output

### delete (bool)

! Please use with care, as this cannot be undone

When set to ``True``, the lower resolution duplicate images that were found by difPy are deleted from the folder(s). 

The images are deleted based on the `lower_quality` output as described under section [output](https://github.com/elisemercury/Duplicate-Image-Finder/wiki/difPy-Usage-Documentation#output). After auto-deleting the images, every match group will be left with one single image: the image with the highest quality among its match group.

`delete` asks for user confirmation before deleting the images. To skip the user confirmation, set `silent_del` to ```True```.  
                           
### silent_del (bool)

! Please use with care, as this cannot be undone

When set to ``True``, the user confirmation is skipped and the lower resolution matched images that were found by difPy are automatically deleted from their folder(s). 

## Fast Search Algorithm (FSA)

Since v3.0.0, difPy supports a new Fast Search Algorithm. This algorithm can provide significant performance increases and time complexity reduction when searching for duplicates.

With the classic difPy algorithm, each image would be compared to every other successive image (by order of images found in the directories). Comparing every image is a very precise option, but leads to high time complexity. When searching for duplicates, this time complexity can be reduced by applying FSA. With FSA, difPy compares an image until it finds a duplicate. This duplicate is classified as duplicate, and then excluded from the succeeding search. 

> Example: in the first round, difPy searches for duplicates to imageA and finds imageB and imageC. In the next rounds, the search for duplicates of imageB and imageC will be skipped, since they are all duplicates and no further comparison is required.

Due to its nature, FSA is very efficient when run on duplicate searches, but it is **not advised to be used when searching for similar images**, as the result might be inaccurate. **When searching for similar images, difPy's classic algorithm should be used by setting** `fast_search` **to** `False`.

> Example: imageA might be similar to imageB and imageC, but this does not imply that imageB is similar to imageC. Nevertheless, FSA would assume imageB and imageC to be equally similar and would therefore potentially return wrong results.

When searching for similar images, difPy automatically disables FSA to ensure accurate search results. This applies when `similarity` is set to `low` or if `similarity` is manually set to a value > 200.

### FSA Best Practices

Usually, FSA will be accurate enough to find duplicates with the default difPy settings (`similarity`=`'normal'`). In edge cases, FSA can lead to inaccurate results even when used on default settings. Such an edge case includes, but is not limited to: comparing a high number of images that need **high precision** to be compared: for example, when comparing images that contain **text**. When comparing images with text, it is advised to set `similarity` to `'high'`, **or** to disable Fast Search.

To **increase difPy's precision**, the following settings are recommended:
  * Search for duplicates: `similarity='high'` and `fast_search=True`
  * Search for similar images: `fast_search=False`