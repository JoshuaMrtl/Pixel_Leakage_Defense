# Pixel_Leakage_Defense
This repository contains the open-source implementation of the methodology presented in the research paper: "A methodology for preventing pixel leakage in video communication".  

## Overview 
Virtual background features in modern conferencing tools often suffer from pixel leakage, where raw environmental pixels momentarily bypass segmentation filters during movement or low-light conditions. Malicious actors can exploit these leaks to reconstruct a user's private environment.  The Pixel Leakage Protector provides a proactive blue team defense by redacting sensitive environmental zones at the video source before the feed reaches the communication platform. By flattening the video input, the system ensures that any subsequent segmentation failures only expose non-informative redacted pixels.  

## Key Features
- Deterministic Privacy: Neutralizes sensitive data at the point of origin to prevent reconstruction attacks.  
- Frictionless Integration: Utilizes a headless instance of Open Broadcaster Software (OBS) that operates in the system tray to avoid interrupting the user workflow.  
- User-Controlled Redaction: Allows manual selection of sensitive areas (e.g., doorways, documents, or photographs).  
- Lightweight Design: Built with Python and OpenCV for low latency and resource efficiency.  

## Technical Stack

- Image Processing: OpenCV and NumPy for real-time mask application.  
- GUI: FreeSimpleGUI for interactive zone selection.  
- Virtual Device: pyvirtualcam protocol to register as a standard system camera.  
- Persistence: JSON-formatted configuration files for saving mask presets.  

## Installation

- Install Virtual Camera Driver: Run the provided obs-virtualcam-2.1.2-windows-x64-Installer.exe to enable virtual device emulation. 
(Or you can download it directly from the official OBS Studio link : https://github.com/miaulightouch/obs-virtual-cam)  
- Launch the Application: Execute PixelProtector.exe.
- Configuration: Ensure mask_presets.json is in the same directory to allow the application to save and load your redaction zones.  

## How to Use

- Initialization: Open the application to view the physical camera feed.  
- Redaction: Use the mouse to draw rectangular masks over sensitive areas in your background.  
- Persistence: Save these zones as a preset for your specific location.  
- Activation: Click "Activate Camera" to trigger the sanitized virtual stream.  
- Platform Setup: In Zoom, Microsoft Teams, or Google Meet, select the OBS Virtual Camera as your video input device.  