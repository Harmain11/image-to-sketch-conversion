# Image to Sketch Conversion

## Overview
This notebook demonstrates how to convert an image into a pencil sketch effect using OpenCV. It includes step-by-step processing of images by converting to grayscale, inverting, blurring, and combining layers to produce a sketch-like output. The notebook also includes code snippets for uploading images in Google Colab and interacting with an image processing API.

## Features
- Convert color images to grayscale pencil sketches  
- Image processing using OpenCV functions: color conversion, inversion, blur, and division  
- Upload images to Google Colab for processing  
- Example of sending image data to an external image processing API  
- Save and display the sketch output  

## Tech Stack
- Python  
- Jupyter Notebook / Google Colab  
- OpenCV (cv2)  
- requests library for API calls  
- fastapi and uvicorn for server-side (installation example present)

## How to Use
1. Upload an image file in the notebook (Google Colab supported).  
2. Run the image processing code cell to generate a sketch.  
3. Optionally, send the image to an external FastAPI server for processing and receive the output.  
4. Save and visualize the sketch output within the notebook.

## Status
This notebook is organized and cleaned for professional GitHub presentation.