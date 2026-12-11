### NAME: RAGUL K R <br>
### REG NO: 212224240123 <br> 
### Date: 27/11/2026

## EX. No. 10 : RECORD IMPLEMENTATION OF OPENING AND CLOSING

## Aim
To implement Opening and Closing using Python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV
   
## Algorithm:
### Step1:
Import the necessary packages

### Step2:
Create the Text using cv2.putText

### Step3:
Create the structuring element

### Step4:
Use Opening operation

### Step5:
Use Closing operation

 
## Program:

### NAME : RAGUL K R
### REF NO : 212224240123
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Surya 212224230280', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')
# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('off')
# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)
# Display the result of Closing
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('off')

```

## Output:

### Display the input Image
<img width="483" height="505" alt="image" src="https://github.com/user-attachments/assets/56aa715e-060e-4f05-95ef-a4c8f4125518" />



### Display the result of Opening
<img width="491" height="511" alt="image" src="https://github.com/user-attachments/assets/546275d3-6273-4da1-92e6-0214630d5995" />



### Display the result of Closing
<img width="482" height="511" alt="image" src="https://github.com/user-attachments/assets/17b3dc5d-49dc-448b-9676-da40ce66e07a" />



## Result:
Thus the Opening and Closing operation is used in the image using python and OpenCV.
