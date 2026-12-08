# Image Segmentation Using Thresholding Techniques in OpenCV

## Aim

To segment an image using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques using Python and OpenCV.

The program performs the following operations:

- Global Thresholding
- Adaptive Thresholding
- Otsu's Thresholding

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:

Load the input image using OpenCV.

### Step 3:

Convert the input image into grayscale format.

### Step 4: Global Thresholding

- Select a fixed threshold value.
- Apply thresholding to separate foreground and background pixels.
- Display the thresholded image.

### Step 5: Adaptive Thresholding

- Compute threshold values for small regions of the image.
- Apply Adaptive Mean Thresholding.
- Apply Adaptive Gaussian Thresholding.
- Display the segmented images.

### Step 6: Otsu's Thresholding

- Automatically determine the optimal threshold value.
- Apply Otsu's thresholding technique.
- Display the segmented image.

### Step 7:

Compare the results obtained from Global, Adaptive, and Otsu's thresholding methods.

## Program

## Developed By

**Name: ADITHYA M** 

**Register No:212224230008** 

## Output

### Original Image
```
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("mIDHUN.jpg")

if img is None:
    print("Error: Image not found. Check the file path.")
else:
    img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
    plt.imshow(img_rgb)
    plt.title("Original Image")
    plt.axis("off")
    plt.show()
```

<img width="245" height="168" alt="image" src="https://github.com/user-attachments/assets/70456ec7-e1a1-4392-96be-c2d183ca1a09" />



### ORIGINAL grayscale image
```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("midhun.jpg", cv2.IMREAD_GRAYSCALE)
plt.imshow(img, cmap="gray")
plt.title("Original Grayscale Image")
plt.axis("off")
plt.show()
```
<img width="515" height="320" alt="image" src="https://github.com/user-attachments/assets/a8121b25-f4cc-4a57-aa01-aa9946e02b55" />



### Global Thresholding

```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("midhun.jpg", cv2.IMREAD_GRAYSCALE)
_, result = cv2.threshold(img, 127, 255, cv2.THRESH_BINARY)
plt.imshow(result, cmap="gray")
plt.title("Global Thresholding")
plt.axis("off")
plt.show()
```
<img width="245" height="168" alt="image" src="https://github.com/user-attachments/assets/eb8c90c9-e622-4b52-91be-3e8a4e1797a1" />


### Adaptive Thresholding

```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("midhun.jpg", cv2.IMREAD_GRAYSCALE)
result = cv2.adaptiveThreshold(
    img, 255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11, 2
)
plt.imshow(result, cmap="gray")
plt.title("Adaptive Thresholding")
plt.axis("off")
plt.show()
```
<img width="245" height="168" alt="image" src="https://github.com/user-attachments/assets/b5da5199-875c-47ce-88e4-240ab020f705" />




### Otsu's Thresholding

```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("midhun.jpg", cv2.IMREAD_GRAYSCALE)
_, result = cv2.threshold(
    img, 0, 255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)
plt.imshow(result, cmap="gray")
plt.title("Otsu's Thresholding")
plt.axis("off")
plt.show()
```
<img width="245" height="168" alt="image" src="https://github.com/user-attachments/assets/f4b92c02-cc03-4e89-8386-1408253457be" />





## Result

Thus, image segmentation is successfully performed using **Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding** techniques in OpenCV. 
