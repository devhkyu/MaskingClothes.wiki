MaskingClothes
==============
`MaskingClothes` is an `OpenAPI` that masks images and classifies upper, lower, whole items using Mask-RCNN(matterport).
<br>`<Reference> Smart Coordinator: https://github.com/ChoiHyungKyu/Smart_Coordinator`

![maskrcnn](https://user-images.githubusercontent.com/44195740/85226795-54023d80-b414-11ea-9dc9-c21d0414fcf1.png)

Param & Return Values
---------
```
def __init__(self, img_size=None, threshold=None, gpu_count=None, images_per_gpu=None):
    ...
    
    - img_size(default: 512)
    - threshold(default: 0.7)
    - gpu_count(default: 1)
    - images_per_gpu(default: 1)
```
```
def run(self, IMG_DIR):
    ...
    return img, masked_image, label_type, label, score, complete
    
    - IMG_DIR = directory of image (ex: Images/mask1.jpg)
    - img = Original image (Image)
    - masked_image = Result Image (list of Image)
    - label_type = Upper, Lower, Whole (list)
    - label = Specific category name (list)
    - complete = Whether model detects items well
```