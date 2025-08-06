# Visual Computing Explained

The Colab notebook provided in this repository serves as a hands-on companion to the blog post “What’s the real difference between Image Processing, Analysis, and Computer Vision?”. 
It illustrates key concepts through simple image processing and analysis operations in addition to a computer vision example using BLIP image captioning.

Designed for educational purposes, this notebook focuses on helping readers visualize and understand conceptual distinctions.


## What’s Inside?

The notebook includes commented examples of:
1. Image processing operations:
	- Flipping (horizontal & vertical)
	- Exposure adjustment
	- Shearing

2. Image Analysis operation:
	- Sobel edge detection

3. Computer Vision Example:
	- BLIP-based image captioning (Hugging Face Transformers)


## How to Use?
Open the notebook in Google Colab
Upload your own image or use the provided one
Run the cells step by step to explore each operation

> **Note:** This notebook is intended to be run on Google Colab. No setup is required. All dependencies are either pre-installed or installed within the notebook. However, in case you need to run the code locally, the following is the list of dependencies needed for execution:
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- Requests
- Hugging Face Transformers (`BLIP` model)