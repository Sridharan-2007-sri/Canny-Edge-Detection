# WORKSHOP 3 – EDGE DETECTION USING CANNY EDGE DETECTOR

### **Name:** Sridharan B
### **Register Number:** 212225230272

## Aim
To detect the edges in an image using the Canny Edge Detection technique with OpenCV.

## Requirements
- Python
- Jupyter Notebook / Anaconda
- OpenCV library
- Matplotlib library
- Input image (`my photo.jpeg`)

## Explanation
Edge detection is an image processing technique used to identify the boundaries of objects in an image.

In this workshop, the input image is converted into grayscale and smoothed using Gaussian Blur. Then, the Canny Edge Detector is applied to detect the edges. Finally, the original image and detected edges are displayed using Matplotlib.

## Procedure
1. Import the required libraries.
2. Read the input image in grayscale.
3. Apply Gaussian Blur to reduce noise.
4. Apply the Canny Edge Detector.
5. Display the original image and detected edges.

## Program

```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread('srii.jpg',cv2.IMREAD_GRAYSCALE)

blurred =cv2.GaussianBlur(img, (5,5),0)

edges = cv2.Canny(blurred, 50, 150)

plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()
```

## Output

**Original Image And Detected Image**

<Figure size 1000x500 with 2 Axes><img width="731" height="426" alt="image" src="https://github.com/user-attachments/assets/d992799a-1cd8-4684-8cd0-5d9bd1d786b3" />


## Result

Thus, edge detection was performed successfully using the Canny Edge Detection technique in OpenCV. The edges in the input image were detected and displayed.
