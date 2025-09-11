import RPi.GPIO as GPIO
import time
import cv2
import numpy as np

upperorange = np.array([20, 255, 255])
lowerorange = np.array([10, 100, 100])
upperblue = np.array([120, 205, 185])
lowerblue = np.array([88, 70, 50])

webcam_video = cv2.VideoCapture(2)
counter = 1

GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)

in1 = 5
in2 = 22
in3 = 27
in4 = 17
en = 26
color = 0

GPIO.setup(in1, GPIO.OUT)
GPIO.setup(in2, GPIO.OUT)
GPIO.setup(in3, GPIO.OUT)
GPIO.setup(in4, GPIO.OUT)
GPIO.setup(en, GPIO.OUT)

GPIO.output(in1, GPIO.LOW)
GPIO.output(in2, GPIO.LOW)
GPIO.output(in3, GPIO.LOW)
GPIO.output(in4, GPIO.LOW)

p = GPIO.PWM(en, 1000)
p.start(25)

TRIG = 18
ECHO = 24
maxTime = 0.04

GPIO.setup(TRIG, GPIO.OUT)
GPIO.setup(ECHO, GPIO.IN)

def distance1():
    GPIO.output(TRIG, False)
    time.sleep(0.01)
    GPIO.output(TRIG, True)
    time.sleep(0.00001)
    GPIO.output(TRIG, False)

    pulse_start = time.time()
    timeout = pulse_start + maxTime
    while GPIO.input(ECHO) == 0 and pulse_start < timeout:
        pulse_start = time.time()

    pulse_end = time.time()
    timeout = pulse_end + maxTime
    while GPIO.input(ECHO) == 1 and pulse_end < timeout:
        pulse_end = time.time()

    pulse_duration = pulse_end - pulse_start
    distance = pulse_duration * 17000
    distance = round(distance, 2)
    return distance

TRIG2 = 16
ECHO2 = 25
maxTime2 = 0.04

GPIO.setup(TRIG2, GPIO.OUT)
GPIO.setup(ECHO2, GPIO.IN)

def distance2():
    GPIO.output(TRIG2, False)
    time.sleep(0.01)
    GPIO.output(TRIG2, True)
    time.sleep(0.00001)
    GPIO.output(TRIG2, False)

    pulse_start = time.time()
    timeout = pulse_start + maxTime2
    while GPIO.input(ECHO2) == 0 and pulse_start < timeout:
        pulse_start = time.time()

    pulse_end = time.time()
    timeout = pulse_end + maxTime2
    while GPIO.input(ECHO2) == 1 and pulse_end < timeout:
        pulse_end = time.time()

    pulse_duration = pulse_end - pulse_start
    distance = pulse_duration * 17000
    distance = round(distance, 2)
    return distance

def orangefinder():
    success, video = webcam_video.read()
    if not success:
        return 0
    img = cv2.cvtColor(video, cv2.COLOR_BGR2HSV)
    maskorange = cv2.inRange(img, lowerorange, upperorange)
    mask_contours, hierarchy = cv2.findContours(maskorange, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    
    for mask_contour in mask_contours:
        if cv2.contourArea(mask_contour) > 500:
            return 1
    return 0

def bluefinder():
    success, video = webcam_video.read()
    if not success:
        return 0
    img = cv2.cvtColor(video, cv2.COLOR_BGR2HSV)
    maskblue = cv2.inRange(img, lowerblue, upperblue)
    mask_contoursblue, hierarchy = cv2.findContours(maskblue, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    
    for mask_contourblue in mask_contoursblue:
        if cv2.contourArea(mask_contourblue) > 500:
            return 1
    return 0

while True:
    success, video = webcam_video.read()
    if not success:
        continue
        
    img = cv2.cvtColor(video, cv2.COLOR_BGR2HSV)
    maskorange = cv2.inRange(img, lowerorange, upperorange)
    maskblue = cv2.inRange(img, lowerblue, upperblue)
    
    mask_contours, _ = cv2.findContours(maskorange, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    mask_contoursblue, _ = cv2.findContours(maskblue, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)

    orange_detected = any(cv2.contourArea(contour) > 500 for contour in mask_contours)
    blue_detected = any(cv2.contourArea(contour) > 500 for contour in mask_contoursblue)
    
    if orange_detected:
        color = 1
        break
    elif blue_detected:
        color = 2
        break

if color == 1:
    print("Orange detected - starting orange tracking")
    while True:
        if counter >= 12:
            GPIO.output(in1, GPIO.LOW)
            GPIO.output(in2, GPIO.LOW)
            GPIO.output(in3, GPIO.LOW)
            GPIO.output(in4, GPIO.LOW)
            break

        if orangefinder() == 1:
            counter += 1
            print(f"Orange count: {counter}")

        purble = distance1()
        yellow = distance2()
        
        if purble > 90:
            purble = 90
        if yellow > 90:
            yellow = 90

        if purble > yellow:
            GPIO.output(in1, GPIO.HIGH)
            GPIO.output(in3, GPIO.HIGH)
            p.ChangeDutyCycle(43)
            time.sleep(0.3)
            GPIO.output(in1, GPIO.LOW)
            GPIO.output(in3, GPIO.LOW)
            
            GPIO.output(in1, GPIO.HIGH)
            GPIO.output(in4, GPIO.HIGH)
            p.ChangeDutyCycle(90)
            time.sleep(0.6)
            GPIO.output(in1, GPIO.LOW)
            GPIO.output(in4, GPIO.LOW)
            
        elif yellow > purble:
            GPIO.output(in1, GPIO.HIGH)
            GPIO.output(in4, GPIO.HIGH)
            p.ChangeDutyCycle(60)
            time.sleep(0.2)
            GPIO.output(in1, GPIO.LOW)
            GPIO.output(in4, GPIO.LOW)
            
            GPIO.output(in3, GPIO.HIGH)
            GPIO.output(in1, GPIO.HIGH)
            p.ChangeDutyCycle(90)
            time.sleep(0.2)
            GPIO.output(in3, GPIO.LOW)
            GPIO.output(in1, GPIO.LOW)
            
        else:
            GPIO.output(in1, GPIO.HIGH)
            p.ChangeDutyCycle(82)
            time.sleep(0.1)
            GPIO.output(in1, GPIO.LOW)

elif color == 2:
    print("Blue detected - starting blue tracking")
    while True:
        if counter >= 12:
            GPIO.output(in1, GPIO.LOW)
            GPIO.output(in2, GPIO.LOW)
            GPIO.output(in3, GPIO.LOW)
            GPIO.output(in4, GPIO.LOW)
            break

        if bluefinder() == 1:
            counter += 1
            print(f"Blue count: {counter}")

        purble = distance1()
        yellow = distance2()
        
        if purble > 90:
            purble = 90
        if yellow > 90:
            yellow = 90

        if purble > yellow:
            GPIO.output(in1, GPIO.HIGH)
            GPIO.output(in3, GPIO.HIGH)
            p.ChangeDutyCycle(90)
            time.sleep(0.6)
            GPIO.output(in1, GPIO.LOW)
            GPIO.output(in3, GPIO.LOW)
            
            GPIO.output(in1, GPIO.HIGH)
            GPIO.output(in4, GPIO.HIGH)
            p.ChangeDutyCycle(43)
            time.sleep(0.2)
            GPIO.output(in1, GPIO.LOW)
            GPIO.output(in4, GPIO.LOW)
            
        elif yellow > purble:
            GPIO.output(in1, GPIO.HIGH)
            GPIO.output(in4, GPIO.HIGH)
            p.ChangeDutyCycle(90)
            time.sleep(0.2)
            GPIO.output(in1, GPIO.LOW)
            GPIO.output(in4, GPIO.LOW)
            
            GPIO.output(in3, GPIO.HIGH)
            GPIO.output(in1, GPIO.HIGH)
            p.ChangeDutyCycle(60)
            time.sleep(0.2)
            GPIO.output(in3, GPIO.LOW)
            GPIO.output(in1, GPIO.LOW)
            
        else:
            GPIO.output(in1, GPIO.HIGH)
            p.ChangeDutyCycle(82)
            time.sleep(0.1)
            GPIO.output(in1, GPIO.LOW)

webcam_video.release()
GPIO.cleanup()
print("Program finished")
