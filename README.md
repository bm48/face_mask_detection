# Face Mask😷 Detection using TensorFlow

[![forthebadge made-with-python](http://ForTheBadge.com/images/badges/made-with-python.svg)](https://www.python.org/)                 
[![Python 3.7](https://img.shields.io/badge/python-3.7-blue.svg)](https://www.python.org/downloads/release/python-370/)   

## Installation
- Install Anaconda (`Python 3.7`) & Tensorflow GPU (TensorFlow 1.15)
- First Download Object Detection official code from [here](https://github.com/tensorflow/models)
- Then Download this Repository via GIT or zip.
- Extract `Training.zip` from this repository.
- Copy all the files & folders from this repository.
- Go to the `master/research/object_detection` and paste all files & folders there.
- Open `face_mask_detection.ipynb` in Jupyter and provide the image path where you want to detect mask (as mentioned in code).

## Training Process

- Created a custom image dataset with proper labeling
- Used Image Labeling tool for annotation
- Configured the model for training
- Used `Faster_RCNN_Inception_ResNet_v2` model
- Trained the model for approximately 4 hours, achieving a final loss of `0.053`
- Model was trained on NVIDIA GPU with CUDA support (TensorFlow-GPU)

## Screenshots

<img src="/result1.jpg">
<img src="/result2.jpg">
<img src="/result.jpg">
<img src="result4.jpg">

## Note
- Images are taken from the internet for testing purposes only. 
