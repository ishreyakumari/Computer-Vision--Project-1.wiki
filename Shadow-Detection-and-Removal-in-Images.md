# Proposal  
**Title:** Shadow Detection and Removal in Images  
**Author:** Shreya Kumari

---

## I. Introduction

Shadows in images are a common challenge in computer vision tasks, especially in outdoor or uncontrolled lighting environments. These shadows can interfere with essential operations such as object detection, segmentation, and tracking by introducing misleading dark regions that don’t represent actual object boundaries.  

The goal of shadow removal is to separate the shadow regions from the rest of the image and then restore those regions to match the surrounding illumination. While traditional methods rely on thresholding and morphological operations, newer techniques leverage advanced color space transformations and statistical models for better results. This project explores simple yet effective shadow detection and removal techniques using color space analysis (e.g., HSV, LAB), image segmentation, and morphological filtering. We also look into real-world applications and the limitations of current approaches.

---

## II. Problem Statement

Shadows degrade image quality and introduce significant noise in visual perception for computer vision systems. They can cause:

- False edges in object detection.
- Loss of detail in occluded regions.
- Incorrect classification or segmentation results.

The problem is to detect and remove shadows without losing important structural or textural information in the image. The challenge is even greater in complex scenes with multiple light sources or uneven surfaces.

---

## III. Drawbacks of Traditional Methods

### **Thresholding (e.g., in RGB/HSV)**
- Very sensitive to lighting conditions.
- Not adaptive to different shadow intensities or colors.
- Can misclassify dark objects as shadows.

### **Morphological Filtering**
- Removes shadows partially but may also distort object boundaries.
- Limited by the choice of kernel size and shape.
- Not robust in cluttered scenes.

### **Gradient-Based Approaches**
- Detects shadow edges, but struggles with soft shadows.
- Fails in low-contrast areas or complex backgrounds.

---

## IV. What is Shadow Detection?

Shadow detection involves identifying pixels that belong to a shadow region. These regions typically have:

- Lower intensity (brightness) than non-shadow areas.
- Slight shifts in color hue (depending on the surface and light source).
- Consistent geometric patterns, often aligned with object silhouettes.

Detection is often performed in **HSV** or **LAB** color spaces because they separate luminance from chromatic information, making it easier to isolate shadow regions.

---

## V. Why Shadow Removal?

Removing shadows helps improve performance in higher-level vision tasks. Benefits include:

- Cleaner object detection and segmentation.
- More accurate tracking in videos.
- Better aesthetic quality for photography and editing.

A successful shadow removal system should:

- Detect shadows accurately, regardless of light source direction or scene complexity.
- Restore occluded regions using neighboring context.
- Preserve edges and textures without introducing artifacts.

---

## VI. Techniques for Shadow Detection and Removal

### **HSV Color Space + Thresholding**
- Shadows have low saturation and brightness.
- Use hue, saturation, and value thresholds to create binary shadow masks.

### **LAB Color Space Analysis**
- Shadows show strong difference in L (lightness) channel.
- a/b channels help differentiate colored shadows from background.

### **Morphological Operations**
- Remove small noise and connect fragmented shadow regions.
- Helps clean up the binary masks.

### **Inpainting and Region Filling**
- Replace shadow pixels using neighboring non-shadow pixels.
- Can be done using OpenCV’s `inpaint()` or manual averaging.

---

## VII. Challenges

### **Distinguishing Shadows from Dark Objects**
- Dark-colored surfaces may be wrongly classified as shadows.

### **Soft or Fuzzy Shadows**
- Gradual transitions between light and shadow are hard to detect.
- Require adaptive thresholding or gradient-based masks.

### **Multiple Light Sources**
- Creates overlapping or colored shadows, harder to model.

### **Real-Time Processing**
- Shadow removal must be fast for video or robotic applications.
- Many existing methods are too slow or unstable for live systems.

---

## VIII. Future Scope

### **Deep Learning-Based Shadow Removal**
- CNN or GAN-based methods trained on paired shadow/non-shadow datasets.
- Capable of learning complex lighting patterns and context-aware restoration.

### **Multi-Modal Fusion**
- Combining visual data with depth or infrared to improve shadow detection.
- Could be used in autonomous driving, robotics, or AR.

### **Automatic Scene Adaptation**
- Systems that auto-tune thresholds based on scene brightness or texture.
- Improves generalization across indoor/outdoor and day/night scenarios.

### **Real-Time Shadow Removal for Video**
- Leveraging GPU-based OpenCV or TensorRT for frame-by-frame processing.
- Applications in drone footage, security cams, and mobile AR.

---

## IX. References

[1] Sanin, A., Sanderson, C., & Lovell, B. C. (2010). *Shadow Detection: A Survey and Comparative Evaluation of Recent Methods*, IEEE Transactions on Pattern Analysis and Machine Intelligence.

[2] OpenCV Q&A Forum – [How to detect and remove shadows](https://answers.opencv.org/question/179173/how-to-detect-and-remove-shadows/)

---