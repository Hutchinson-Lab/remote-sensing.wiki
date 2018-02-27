python2.7/site-packages/torchvision/datasets/folder.py", line 103, in __init__
    "Supported image extensions are: " + ",".join(IMG_EXTENSIONS)))
RuntimeError: Found 0 images in subfolders of: gee_data/train
Supported image extensions are: .jpg,.jpeg,.png,.ppm,.bmp,.pgm

--add ".gif" to torchvision/datasets/folder.py
