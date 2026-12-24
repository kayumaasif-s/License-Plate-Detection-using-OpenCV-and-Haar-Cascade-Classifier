# License Plate Detection using OpenCV and Haar Cascade Classifier
## Name: DHAMODHARAN S
## Register Number: 212225230049
## Aim
To implement a License Plate Detection system using OpenCV and Haar Cascade Classifier, draw bounding boxes, crop the detected region, and blur the license plate to improve privacy. The detection accuracy is improved by tuning Haar Cascade parameters.

## Software Used
Python 3.7 or above  
OpenCV (opencv-python)  
NumPy  
Matplotlib  
Jupyter Notebook (Anaconda)  
Haar Cascade File: haarcascade_russian_plate_number.xml

## Algorithm
1.Import necessary libraries such as OpenCV and Matplotlib  
2.Read the input vehicle image  
3.Convert the original image to grayscale for faster computation  
4.Load the Haar Cascade classifier for license plate detection  
5.Detect license plate using detectMultiScale function  
6.Draw rectangle around detected area  
7.Crop the detected region using numpy slicing with (x, y, w, h) values  
8.Apply median blurring on the cropped region  
9.Replace the original region with blurred version  
10.Display final result using Matplotlib




## Output

### Input Image
<img width="800" height="400" alt="Screenshot 2025-11-22 233020" src="https://github.com/user-attachments/assets/97f14cae-797d-4771-b071-21b713a68ef7" />

### Detected Image
<img width="800" height="400" alt="Screenshot 2025-11-22 233031" src="https://github.com/user-attachments/assets/4964d7b6-8b70-4b57-97bd-c632af58fa73" />

### Blurred Imgae
<img width="800" height="400" alt="Screenshot 2025-11-22 233046" src="https://github.com/user-attachments/assets/e509829f-0456-4ded-ae98-720b984edf56" />

## Modification Done

Parameter tuning was performed by adjusting scaleFactor and minNeighbors values in detectMultiScale to improve accuracy and reduce false detections. Median blur was applied to protect license plate information.

## Result

The License Plate Detection system was successfully implemented using OpenCV and Haar Cascade. The detected license plate region was blurred using median filtering. The modified values improved overall detection performance and output quality.

## Conclusion

This workshop demonstrates how classical computer vision methods like Haar Cascades can be used for real-time applications such as automated toll systems, smart parking, and traffic surveillance. Proper preprocessing and parameter tuning significantly improve detection results.


