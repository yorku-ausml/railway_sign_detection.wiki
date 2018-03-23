## Introduction
We are developing a railway sign detector in night images.

The sign detector is supposed to detect QR-code and variants of Bu sign.

Furthermore, it needs to run real-time (>= 10 Hz) and work in resource-limited system, such as GTX 1050 with 2GB memory.
<br/>
<br/>

## Step 1: undistorting all the given images and gathering images-to-be-annotated
* Status: Done at Mar 22 2018.
* Worker: Jungwon and Kang
* Undistorted 70657 images.
* Gathered 1757 images-to-be-annotated among 70657 images.
<br/>

## Step 2: annotating bounding boxes
* Status: Not done yet
* Worker: Supporters
<br/>

## Step 3: dividing the entire annotated images into training/testing set
* Status: Not done yet
* Worker: Jungwon and Kang
<br/>

## Step 4: image processing
* Status: Not done yet
* Worker: Jungwon
* Task: 
  - Finding a specific area in which a sign is expected to appear
  - Preprocessing for making sign distinctive
  - Augmenting the training images
* To do:
  - Writing scripts for all the tasks
<br/>

## Step 5: training
* Status: Not done yet
* Worker: Kang
* Task:
  - Training
* To do:
  - Training (with a specific area in an image)
<br/>

## Step 6: testing 
* Status: Not done yet
* Worker: Jungwon
* Task:
  - Making a result movie that includes a result for image sequences.
  - Making a numerical result (such as precision & recall)
* To do:
  - Install darknet-ros
  - Testing (with a specific area in an image)
  - Writing a script for computing a numerical result

