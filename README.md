# Computer Vision Fundamentals - Day 1 (OpenCV)

This repository contains my practical assignment on basic image operations using Python and OpenCV in Google Colab.

## Assignment Tasks Implemented
-  Load an image using OpenCV
-  Display the image in Google Colab
-  Print the image shape `(H, W, C)`
-  Print the image height and width
-  Separate the RGB color channels
-  Convert the image to Grayscale
-  Display each channel separately

## Key Learning: Local Computer vs. Google Colab
* **Local Computer:** Running `cv2.imshow()` on a local machine (VS Code/PyCharm) opens a separate popup window on the screen.
* **No GUI in Cloud:** Google Colab runs on cloud servers (Linux VMs) without a physical display screen (GUI). Therefore, `cv2.imshow()`, `cv2.waitKey()`, and `cv2.destroyAllWindows()` do not work and can crash the session. Instead, `cv2_imshow()` from `google.colab.patches` is used to display images directly inside the browser.

## Tools Used
* Python
* OpenCV (`cv2`)
* Google Colab

