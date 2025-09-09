# Shadow Detection and Removal in Images

**Author:** Shreya Kumari

---

## Proposal Paragraph

Shadow detection and removal is a lesser-known but important problem in computer vision. Shadows can interfere with tasks like object detection, tracking, and image segmentation by creating misleading shapes and colors. In this tutorial, I will explore simple image processing techniques to detect and remove shadows from photographs or video frames. Using color space analysis (especially in HSV and LAB), thresholding, and morphological operations in OpenCV, we can identify shadow regions based on their low brightness and altered hue. I will also look at how shadows are handled in advanced vision tasks like autonomous driving and satellite imaging. This topic is simple to implement, visually impressive, and teaches core image processing concepts like illumination handling, segmentation, and filtering.

---

## Table of Contents

### 1. Introduction and Problem Definition
- What is shadow detection?
- Why shadows are a problem in computer vision
- Examples of applications: autonomous driving, surveillance, image editing

### 2. How Shadows Appear in Images
- Understanding light, surface, and camera interaction
- Difference between cast shadows and self shadows

### 3. Detecting Shadows Using Image Processing
- Using HSV and LAB color spaces to isolate dark regions
- Thresholding and masking shadow areas
- Morphological operations to clean up masks

### 4. Removing Shadows
- Basic inpainting techniques
- Brightness and contrast adjustment
- Using simple blending or averaging from surrounding pixels

### 5. Successes and Failures
- When the methods work well (e.g., static lighting, flat surfaces)
- When they fail (e.g., complex textures, soft shadows)

### 6. Challenges
- Differentiating between shadows and dark objects
- Real-time performance in videos
- Lighting variation and color consistency

### 7. Interview with a Researcher
- I will contact a professor or student working on image enhancement or low-light computer vision to ask how shadows affect their work

### 8. Future and Conclusions
- Shadow removal in deep learning methods
- Potential in improving performance of other CV systems (detection, segmentation)
- Labs working on robust vision under changing illumination

---

## Sources

1. Sanin, A., Sanderson, C., & Lovell, B. C. (2010). *Shadow Detection: A Survey and Comparative Evaluation of Recent Methods*. IEEE Transactions on Pattern Analysis and Machine Intelligence.

2. OpenCV Q&A Forum – [How to detect and remove shadows](https://answers.opencv.org/question/179173/how-to-detect-and-remove-shadows/)