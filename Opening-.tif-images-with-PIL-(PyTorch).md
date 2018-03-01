Torchvision uses [PIL](https://pillow.readthedocs.io/en/latest/) for manipulating images. Although PIL is designed to work with .tif files, torchvision does not include .tif files by default. 
## Adding .tif files to torchvision
* open python2.7/site-packages/torchvision/datasets/folder.py 
* change `IMG_EXTENSIONS = ['.jpg', '.jpeg', '.png', '.ppm', '.bmp', '.pgm']` to `IMG_EXTENSIONS = ['.jpg', '.jpeg', '.png', '.ppm', '.bmp', '.pgm', **'.tif'**]`
* if '.tif' has not been added to IMG_EXTENSIONS in /torchvision/datasets/folder.py, you will get an error similar to:  
> python2.7/site-packages/torchvision/datasets/folder.py", line 103, in init "Supported image extensions are: " + ",".join(IMG_EXTENSIONS)))  
RuntimeError: Found 0 images in subfolders of: gee_data/train Supported image extensions are: .jpg,.jpeg,.png,.ppm,.bmp,.pgm> 
