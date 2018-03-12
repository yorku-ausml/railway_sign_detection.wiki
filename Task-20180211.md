# Task A: Dataset generation from real images
* Selecting images to be annotated among the entire given images
* Annotating bounding boxes
* Dividing the annotated images into two sets (one for training & the other for testing)

# Task B: Dataset generation from virtual images 
* Building a virtual environment (using Unity)
* Fine-tuning of the virtual environment
* Generating annotated images

# Task C: Training & Testing
* Training Yolo-v2 object detector
* Testing the detector, producing the quantitative result
* Things to be considered for training
  * Preprocessing
  * A way for combination of real images and virtual ones
  * Handling one sign with multiple classes (as the appearance of the sign varies according to the distance)

