# JPG File Mover

## Description

This Python script automatically moves all `.jpg` image files from a source folder to a destination folder. If the destination folder does not exist, it will be created automatically.

## Features

* Moves all `.jpg` files from one folder to another.
* Creates the destination folder if it does not exist.
* Displays the name of each moved file.
* Shows the total number of files moved.

## Requirements

* Python 3.x

## Modules Used

* `os` – for file and folder operations.
* `shutil` – for moving files.

## How It Works

1. The script checks whether the destination folder exists.
2. If not, it creates the destination folder.
3. It scans all files in the source folder.
4. Files with the `.jpg` extension are moved to the destination folder.
5. The script displays the moved files and the total count.

## Example

### Source Folder

Images/

* photo1.jpg
* photo2.jpg
* document.pdf

### Destination Folder

Moved_Images/

### Output

Moved: photo1.jpg
Moved: photo2.jpg
Total .jpg files moved: 2

# Usage

```python
source_folder = "Images"
destination_folder = "Moved_Images"
move_jpg_files(source_folder, destination_folder)
