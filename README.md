## Name:PAVITHRA S
## Reg No: 212225040298
# Experiment 6: Real-Time Image Processing and Object Detection Using DroidCam and Raspberry Pi 4
The three sub-experiments are:

a. Grayscale Image Conversion – Convert the live camera video into grayscale images.

b. Motion Detection – Detect movement in the camera video by comparing consecutive frames.

c. Person Detection with Rectangle Marking – Detect humans in the video stream and draw rectangular bounding boxes around detected persons.


# Experiment a: Grayscale Image Conversion Using DroidCam and Raspberry Pi 4
# Aim
To capture live video using an Android mobile phone camera through DroidCam and convert the video frames into grayscale images using OpenCV on Raspberry Pi 4.
# Components Required
1. Raspberry Pi 4 Model B
2. Android smartphone
3. DroidCam mobile application
4. DroidCam client or video streaming service
5. Wi-Fi network
6. Python 3
7. OpenCV library
8. Monitor, keyboard and mouse
# Theory
Image processing is a technique used to manipulate and analyse digital images to extract useful information. In this experiment, a live video stream is captured using an Android smartphone camera through the DroidCam application.

DroidCam converts the smartphone into a network camera by transmitting live video over a Wi-Fi network. Raspberry Pi 4 receives the video stream using its IP address and processes the captured frames using OpenCV.

A colour image generally contains three colour channels: Red, Green, and Blue (RGB). Grayscale conversion transforms a colour image into a single intensity channel representing different shades of gray.

The grayscale intensity is calculated using the weighted contribution of the three colour components:
\[Gray=0.299R+0.587G+0.114B\]

Grayscale conversion reduces image complexity and processing requirements. It is commonly used as a preprocessing technique for image analysis, motion detection, and object recognition.
<img width="1196" height="860" alt="image" src="https://github.com/user-attachments/assets/5f3d16f0-910f-41dd-b2c9-5690a38e356e" />

# Working Principle

1. The Android smartphone captures live video.
2. DroidCam transmits the video stream through Wi-Fi.
3. Raspberry Pi 4 receives the video using the DroidCam stream URL.
4. OpenCV captures individual video frames.
5. Each colour frame is converted into grayscale using the cv2.cvtColor() function.
6. The processed grayscale frames are displayed continuously.
# Procedure
1. Install the DroidCam application on the Android smartphone.
2. Connect the smartphone and Raspberry Pi 4 to the same Wi-Fi network.
3. Start the DroidCam video streaming service.
4. Note the IP address and video streaming port displayed by DroidCam.
5. Open Python on Raspberry Pi 4.
6. Import the OpenCV library using import cv2.
7. Create a video capture object using the DroidCam streaming URL.
8. Read the video frames continuously using cap.read().
9. Convert each captured frame into grayscale using cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY).
10. Display the grayscale video using cv2.imshow().
11. Use the q key to terminate the video stream.
12. Release the camera and close all OpenCV windows.

# Output
* Python Code:
```
import cv2

url = "http://172.17.145.145:4747/video"
cap = cv2.VideoCapture(url)

if not cap.isOpened():
    print("Camera connection failed")
    exit()

print("Camera connected")

previous_frame = None

while True:
    ret, frame = cap.read()

    if not ret:
        print("Frame not received")
        break

    frame = cv2.resize(frame, (320, 240))
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    if previous_frame is None:
        previous_frame = gray.copy()
        continue

    difference = cv2.absdiff(previous_frame, gray)
    change = difference.mean()

    if change > 5:
        status = "Motion Detected"
    else:
        status = "No Motion"

    previous_frame = gray.copy()

    cv2.putText(gray, status, (10, 30),
                cv2.FONT_HERSHEY_SIMPLEX, 0.7, 255, 2)

    cv2.imshow("Motion Detection", gray)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
``` 
* Code execution output
 <img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/fb44dc5f-2245-4af8-b1d8-b57cb39c2b90" />
 
# Result:
The motion detection system was successfully implemented using DroidCam, Raspberry Pi 4, and OpenCV. The system captured consecutive video frames, compared the grayscale images, and identified movement based on changes in pixel intensity. Motion detection was performed locally on Raspberry Pi 4, demonstrating the application of edge computing in video surveillance.
The live video stream from the Android smartphone was successfully captured using DroidCam and processed on Raspberry Pi 4. The colour video frames were converted into grayscale images using OpenCV and displayed in real time.

# Experiment b: Motion Detection Using DroidCam and Raspberry Pi 4
# Aim
To detect the movement of objects or persons in a live video stream captured using an Android smartphone camera through DroidCam and processed using OpenCV on Raspberry Pi 4.
# Theory
Motion detection is a computer vision technique used to identify movement in a sequence of video frames. It is widely used in surveillance systems, security monitoring, traffic monitoring, and industrial automation.

In this experiment, an Android smartphone acts as a camera using the DroidCam application. The live video is transmitted to Raspberry Pi 4 through a Wi-Fi network.

OpenCV is used to capture and process consecutive video frames. Motion is detected by comparing the current frame with a previously captured frame.

The difference between two consecutive frames is calculated using image subtraction. If the difference between the frames exceeds a predefined threshold, the system identifies that movement has occurred.

The process involves:
- Capturing consecutive video frames.
- Converting the frames into grayscale.
- Calculating the difference between frames.
- Applying a threshold to identify significant pixel changes.
- Detecting the regions where movement has occurred.
Raspberry Pi 4 performs the image processing locally. This is an example of edge computing because video data is analysed at the edge device without continuously transmitting the video to a remote cloud server.
# Working Principle

1. The Android smartphone captures live video.
2. DroidCam transmits the video stream to Raspberry Pi 4 through Wi-Fi.
3. OpenCV captures the video frames.
4. The current frame is converted into grayscale.
5. The previous frame is also maintained for comparison.
6. The difference between the current and previous frames is calculated.
7. A threshold is applied to identify significant changes in pixel intensity.
8. If sufficient pixel changes are detected, the system identifies movement.
9. The movement status is displayed on the screen.
Example:
Camera condition	                        Frame comparison	            Output
No movement	                              Very little difference	      No motion detected
Person enters the camera view	            Significant difference	      Motion detected
Person moves within the camera view	      Changes in pixel values	      Motion detected

# Procedure
Step 1: Configure DroidCam
1. Install DroidCam on the Android smartphone.
2. Connect the smartphone and Raspberry Pi 4 to the same Wi-Fi network.
3. Start the DroidCam video streaming service.
4. Note the IP address and video streaming port.
Step 2: Configure Raspberry Pi
1. Open the Python programming environment.
2. Import the OpenCV and NumPy libraries.
3. Create a video capture object using the DroidCam streaming URL.
4. Check whether the camera connection is successful.
5. Read the incoming video frames continuously.
Step 3: Implement motion detection
1. Capture the first video frame.
2. Convert the captured frame into grayscale.
3. Capture the next video frame.
4. Convert the new frame into grayscale.
5. Calculate the difference between the two grayscale frames using cv2.absdiff().
6. Apply a threshold using cv2.threshold() to identify significant pixel changes.
7. Identify the regions of movement using contour detection.
8. Check whether the detected movement exceeds a predefined area threshold.
9. Display the message "Motion Detected" when movement is identified.
10. Otherwise, display "No Motion Detected".
Step 4: Execute the program
1. Run the Python program on Raspberry Pi 4.
2. Observe the live video stream.
3. Keep the camera scene stationary and observe the output.
4. Move a person or object in front of the camera.
5. Observe the changes between consecutive frames.
6. Verify that the system displays "Motion Detected".
7. Stop the movement and observe the output.

# Output
* Python Code:
```
import cv2

url = "http://172.17.145.145:4747/video"
cap = cv2.VideoCapture(url)

if not cap.isOpened():
    print("Camera connection failed")
    exit()

print("Camera connected")

previous_frame = None

while True:
    ret, frame = cap.read()

    if not ret:
        print("Frame not received")
        break

    frame = cv2.resize(frame, (320, 240))
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    if previous_frame is None:
        previous_frame = gray.copy()
        continue

    difference = cv2.absdiff(previous_frame, gray)
    change = difference.mean()

    if change > 5:
        status = "Motion Detected"
    else:
        status = "No Motion"

    previous_frame = gray.copy()

    cv2.putText(gray, status, (10, 30),
                cv2.FONT_HERSHEY_SIMPLEX, 0.7, 255, 2)

    cv2.imshow("Motion Detection", gray)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
``` 
* Code execution output:
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/d7a7d422-9ce2-452f-ab56-6caedfc883db" />
 
# Result
The motion detection system was successfully implemented using DroidCam, Raspberry Pi 4, and OpenCV. The system captured consecutive video frames, compared the grayscale images, and identified movement based on changes in pixel intensity. Motion detection was performed locally on Raspberry Pi 4, demonstrating the application of edge computing in video surveillance.

# Experiment c: Person Detection Using DroidCam and Raspberry Pi 4 with Bounding Boxes
# Aim
To detect human beings in a live video stream captured through DroidCam using Raspberry Pi 4 and OpenCV, and to highlight the detected persons by drawing rectangular bounding boxes around them.
# Components Required
1. Raspberry Pi 4 Model B
2. Android smartphone
3. DroidCam mobile application
4. Wi-Fi network
5. Python 3
6. OpenCV library
7. Pre-trained HOG person detection model
8. Monitor, keyboard and mouse

# Theory
Person detection is a computer vision technique used to identify human beings in images and video streams. It is widely used in surveillance systems, pedestrian monitoring, smart buildings, and security applications. In this experiment, an Android smartphone acts as a camera using DroidCam. The live video is transmitted to Raspberry Pi 4 through a Wi-Fi network. OpenCV is used to process the video frames and detect persons using the Histogram of Oriented Gradients (HOG) feature extraction technique.

HOG is an object detection method that identifies objects based on the distribution of intensity gradients and edge directions within an image. The HOG descriptor extracts important shape and edge information from the image. A pre-trained Support Vector Machine (SVM) classifier is used to identify whether the extracted features represent a human figure. When a person is detected, OpenCV determines the approximate location of the person in the video frame and draws a rectangular bounding box around the detected region. The HOG-based person detector in OpenCV can be initialized using:

cv2.HOGDescriptor_getDefaultPeopleDetector()

Raspberry Pi 4 processes the incoming video frames locally and performs person detection without requiring continuous cloud communication. This demonstrates edge-based computer vision.
# Working Principle
The person detection system works through the following steps:
1. The Android smartphone captures live video.
2. DroidCam transmits the video stream to Raspberry Pi 4.
3. OpenCV captures individual video frames.
4. The captured frame is resized to reduce computational requirements.
5. The HOG descriptor extracts gradient and edge information from the image.
6. The pre-trained SVM classifier analyses the extracted features.
7. If a human figure is identified, the detector returns the location of the person.
8. OpenCV draws a rectangular bounding box around the detected person.
9. The processed video is displayed with the detected person highlighted.
# Procedure
Step 1: Configure DroidCam
1. Install DroidCam on the Android smartphone.
2. Connect the smartphone and Raspberry Pi 4 to the same Wi-Fi network.
3. Start the DroidCam video streaming service.
4. Note the IP address and video streaming port.
5. Verify that the video stream is accessible from Raspberry Pi.
   
Step 2: Configure the Python environment
1. Open the Python programming environment on Raspberry Pi 4.
2. Install the OpenCV library.
3. Import the required libraries, such as cv2 and imutils, if used.
4. Create a video capture object using the DroidCam streaming URL.
5. Check whether the camera connection is successful.
   
Step 3: Initialize the person detector
1. Create a HOG descriptor using cv2.HOGDescriptor().
2. Load the pre-trained people detector using cv2.HOGDescriptor_getDefaultPeopleDetector().
3. Set the detector using hog.setSVMDetector().
4. Configure the frame resizing parameters to reduce processing time.
   
Step 4: Perform person detection
1. Capture the live video frames from DroidCam.
2. Read each frame using cap.read().
3. Resize the captured frame to a suitable resolution.
4. Apply the HOG person detection algorithm using hog.detectMultiScale().
5. Obtain the coordinates of the detected persons.
6. Use the coordinates to draw rectangular bounding boxes around the detected persons using cv2.rectangle().
7. Display the processed video using cv2.imshow().
   
Step 5: Execute the program
1. Run the Python program on Raspberry Pi 4.
2. Observe the live video stream.
3. Stand in front of the smartphone camera.
4. Verify that the system identifies the person.
5. Observe the rectangular bounding box around the detected person.
6. Move another person into the camera view and observe the detection output.
7. Press the q key to terminate the program.

# Output
* Python Code:
```
import cv2

url = "http://172.17.145.145:4747/video"
cap = cv2.VideoCapture(url)

if not cap.isOpened():
    print("Camera connection failed")
    exit()

print("Camera connected")

hog = cv2.HOGDescriptor()
hog.setSVMDetector(cv2.HOGDescriptor_getDefaultPeopleDetector())

while True:
    ret, frame = cap.read()

    if not ret:
        print("Frame not received")
        break

    frame = cv2.resize(frame, (320, 240))

    persons, weights = hog.detectMultiScale(
        frame, winStride=(4, 4),
        padding=(8, 8), scale=1.05
    )

    for (x, y, w, h) in persons:
        cv2.rectangle(frame, (x, y),
                      (x+w, y+h), (0, 255, 0), 2)

        cv2.putText(frame, "Person", (x, max(15, y-10)),
                    cv2.FONT_HERSHEY_SIMPLEX,
                    0.6, (0, 255, 0), 2)

    cv2.imshow("Person Detection", frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```
* Code execution output:
 <img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/ad65821d-4266-4606-a7e3-8b28a22a598b" />
 
# Result
The person detection system was successfully implemented using DroidCam, Raspberry Pi 4, and OpenCV. The live video stream was captured and processed using the pre-trained HOG and SVM-based person detection algorithm. Human figures detected in the video were highlighted using rectangular bounding boxes, demonstrating the application of edge computing in real-time human detection.
