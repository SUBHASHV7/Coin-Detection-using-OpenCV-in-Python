# Coin-Detection-using-OpenCV-in-Python

## Name : Subhash V
## Reg No : 212224240163

# AIM
To develop a coin detection system using Python and OpenCV by processing an input image, detecting coin edges using the Canny edge detection method, and counting the total number of coins.

# OBJECTIVE

1. To load and process the input coin image using OpenCV.

2. To convert the original image into a grayscale image.

3. To apply Gaussian Blur to remove noise.

4. To detect coin edges using the Canny edge detection technique.

5. To identify contours and detect individual coins.

6. To count and display the detected coins with numbered circles.

# ALGORITHM

1. Import the required libraries such as OpenCV, NumPy and Matplotlib.

2. Load the input coin image using cv2.imread().

3. Convert the original image into a grayscale image using cv2.cvtColor().

4. Apply Gaussian Blur to reduce noise and use Canny edge detection to identify edges.

5. Find the contours in the edge-detected image using cv2.findContours().

6. Filter small contours and detect coins using contour area and minimum enclosing circles.

7. Draw green circles and number each detected coin.

8. Display the original image, grayscale image, blurred image, edge image and final coin detection output.

# PROGRAM

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
import os

image_path = r"E:\College\THIRD YEAR\5TH SEM\DIPT\coins.jpg"

# Load image
image = cv2.imread(image_path)
if image is None:
    raise FileNotFoundError(f"Image not found at {image_path}")

gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)


blurred = cv2.GaussianBlur(gray, (11, 11), 0)
edges = cv2.Canny(blurred, 30, 150)

contours, _ = cv2.findContours(edges.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

output = image.copy()

coin_count = 0
for contour in contours:
    # Filter out small contours (noise)
    area = cv2.contourArea(contour)
    if area < 300:
        continue

    # Draw contour
    ((x, y), radius) = cv2.minEnclosingCircle(contour)
    if radius > 15:
        coin_count += 1
        cv2.circle(output, (int(x), int(y)), int(radius), (0, 255, 0), 2)
        cv2.putText(output, f"{coin_count}", (int(x - 10), int(y + 10)),
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)

print(f"Total coins detected: {coin_count}")

plt.figure(figsize=(12, 6))
plt.subplot(1, 2, 1)
plt.title("Original Image")
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt.subplot(1, 2, 2)
plt.title(f"Detected Coins: {coin_count}")
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.show()

fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap='gray')
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2].imshow(blurred, cmap='gray')
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap='gray')
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4].imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt.tight_layout()
plt.show()
```

# OUTPUT

<img width="950" height="278" alt="download" src="https://github.com/user-attachments/assets/71215941-ba18-4633-ae8d-dadd727568e5" />


<img width="1990" height="255" alt="download" src="https://github.com/user-attachments/assets/88be2816-8346-433d-98af-c47d939f6383" />

# RESULT

Thus, the coin detection system was successfully implemented using Python and OpenCV. The coins were detected, highlighted with green circles, numbered, and the total number of detected coins was displayed.



