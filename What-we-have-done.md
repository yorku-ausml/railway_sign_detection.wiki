## Applying TT100K network for detecting small signs (June 2017)

- We used a network, called [TT100K](http://cg.cs.tsinghua.edu.cn/traffic-sign/).
- It was implemented using Caffe, which is perhaps before than ver 1.0.
- With the pre-trained network provided in their [website](http://cg.cs.tsinghua.edu.cn/traffic-sign/), we just tested the network on our testing images in order to see roughly the performance in detecting small signs.
- The testing images are from our own Edmonton dataset.
- For the testing, we used a laptop with NVIDIA GeForce 1050 (2GB Frame Buffer). 
- We showed that the TT100K could detect quite small signs by means of an image pyramid. However, it took 27s per an image, which is too slow for real-time processing.

- This is the result video.
    - **To be added**

- The following documents are ones that we made.
    - [document 1 (20170524)](https://github.com/yorku-ausml/railway_sign_detection/blob/master/doc/tt100k/1_tt100k_20170524.pdf)
    - [document 2 (20170717)](https://github.com/yorku-ausml/railway_sign_detection/blob/master/doc/tt100k/2_tt100k_20170717.pdf)
    - [document 3 (20170927)](https://github.com/yorku-ausml/railway_sign_detection/blob/master/doc/tt100k/3_tt100k_20170927.pdf)

- The following papers are directly related to the TT100K.
    - Z. Zhu, et al, "[Traffic-Sign Detection and Classification in the Wild](https://www.cv-foundation.org/openaccess/content_cvpr_2016/papers/Zhu_Traffic-Sign_Detection_and_CVPR_2016_paper.pdf)", CVPR 2016.
    - P. Sermanet, et al, "[Overfeat: Integrated Recognition, Localization and Detection using Convolutional Networks](https://arxiv.org/abs/1312.6229)", ICLR 2014.
    - B. Huval, et al, "[An Empirical Evaluation of Deep Learning on Highway Driving](https://arxiv.org/abs/1504.01716)", arXiv:1504.01716 [cs.RO] Apr 17 2015.
    - C. Szegedy, et al "[Deep Neural Networks for Object Detection](https://papers.nips.cc/paper/5207-deep-neural-networks-for-object-detection.pdf)", NIPS 2013.
<br/><br/><br/>


## Using YOLO-v2 network for detecting two signs (Nov 2017)
- Target signs: two signs - QR code, Bu sign
- [Darknet](https://pjreddie.com/darknet/)
- [Darknet-ros](https://github.com/leggedrobotics/darknet_ros)
- Durham dataset
    - QR code: real
    - Bu sign: synthetic
- Video: **To be added**
- **Where is the dataset?**
- **Where is the weight file?**
- **darknet-ros setting description document**
- **To be added** (result video)
<br/><br/>


## Using YOLO-v2 network for detecting two signs in night images (Mar 2018)
- **To be added: guideline for annotation**
- **To be adeed: excel file**
- German dataset (20171121)
- annotation tool
    - [BBox-Label-Tool](https://github.com/puzzledqs/BBox-Label-Tool)
- Yolo-v2 training - [How to train YOLOv2 to detect custom objects](https://timebutt.github.io/static/how-to-train-yolov2-to-detect-custom-objects/)
- **To be added** (result video)




