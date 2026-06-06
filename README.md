# Counting Objects

A computer vision project that counts objects in an image using OpenCV. The example uses coin counting with edge detection and contour analysis.

## How it works

1. Loads an image and converts it to grayscale
2. Applies Gaussian blur to reduce noise
3. Detects edges using the Canny algorithm
4. Dilates edges to close gaps
5. Finds contours using OpenCV's `findContours`
6. Draws the contours and prints the object count

## Requirements

- Python 3
- OpenCV (`cv2`)
- NumPy
- Matplotlib

## Usage

```bash
python counting-objects.py
```

The script processes `coins.png` and outputs the number of detected objects.

## Example

Input: `coins.png` (image with coins)

Output: `coins in the image : <count>`

## Customization

Replace `coins.png` with your own image to count objects in different contexts. Adjust `cv2.Canny` threshold values and the Gaussian blur kernel size to fine-tune detection for your specific use case.
