# ANCS-CAMERA-REMOTE
ANCS Camera Remote


This code is for the Waveshare ESP32 S3 ETH that is near camera and connected to camera over ethernet. 
Camera may use a 1Gbps USB-C adapter (100Mbps adapters does not work) if no ethernet is directly on camera 

it will receive wireless data from the Base using ESP-NOW

Camera receiver can talk to camera standalone without a Base:
this scenario is if camera is out of range but focus and zoom is still controlled but external handles (if you make handles and circuits for that) 

But in Base connected mode:
All camera color is controlled (if enabled in base config) 
IP settings for Camera remote is controlled by Base.
Focus, iris and Zoom is controlled by Atem and Camera remote (With External handles)





# Uploading Firmware

**Board:** ESP32S3 Dev Module
**Power:** via PoE or USB-C
**Select COM Port:** Each board has a unique, consistent COM port.

> [!CAUTION]
> Only when uploading first time use "Erase All Flash Before Sketch Upload" as enabeled.
> 
> Next upload will clear all stored settings done in Web Setup!

<img width="492" height="686" alt="image" src="https://github.com/user-attachments/assets/6f949b59-9206-4541-ac31-7644b4ff46b2" />

**Upload:**
- Camera Receiver code

📦 [Download Code](https://github.com/Magnusvals/ANCS-CAMERA-REMOTE/releases) (Releases Tab)
