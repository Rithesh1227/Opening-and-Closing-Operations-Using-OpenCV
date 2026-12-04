# Opening-and-Closing-Operations-Using-OpenCV
## Developed By
### Name:Rithesh S
### Register No: 212225220084
## Aim
To write a Python program using OpenCV to perform morphological Opening and Closing operations on an image.

## Algorithm
Step 1:
Import the necessary packages, including OpenCV, NumPy, and Matplotlib.

Step 2:
Load the input image using cv2.imread().

Step 3:
Create a structuring element (kernel) of size 5 × 5 using cv2.getStructuringElement().

Step 4: Opening Operation
Apply the Opening operation using cv2.morphologyEx().
Opening is performed by applying Erosion followed by Dilation.
It helps remove small foreground noise and unwanted objects.
Step 5: Closing Operation
Apply the Closing operation using cv2.morphologyEx().
Closing is performed by applying Dilation followed by Erosion.
It helps fill small holes and gaps in foreground objects.
Step 6:
Convert the original, Opening, and Closing images from BGR to RGB format using cv2.cvtColor().

Step 7:
Display the original image, Opening result, and Closing result using Matplotlib.
## Program
```

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, '       Rithesh S', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)

# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)

# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')


# Convert images from BGR to RGB for Matplotlib
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
opening_image_rgb = cv2.cvtColor(opening_image, cv2.COLOR_BGR2RGB)
closing_image_rgb = cv2.cvtColor(closing_image, cv2.COLOR_BGR2RGB)

# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')

# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')
```

## Output

### Original Image
<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/f3758cb1-79cc-4c59-86df-50486c188ad2" />

### Opening Operation
<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/f27175cc-d91a-42d9-bc3f-53b24ee71f45" />

### Closing Operation
<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/960362f0-4d8f-49ab-92b5-01bab19ccb51" />

## Result
Thus, the morphological operations Opening and Closing are successfully implemented using OpenCV.
