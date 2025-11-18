# Invisibility Cloth Effect

A Python application that creates a "magical" invisibility effect using computer vision and color detection. This project uses OpenCV to detect a yellow cloth and replace it with the background, creating an illusion of invisibility.

## Prerequisites

- Python 3.x
- OpenCV (`cv2`)
- NumPy

## Installation

```bash
pip install opencv-python numpy
```

## How It Works

1. **Background Capture**
   - The program first captures the static background by taking multiple frames
   - The user must ensure the frame is clear during this phase
   - Background is averaged over 80 frames for stability

2. **Color Detection**
   - Uses HSV color space to detect yellow colored objects
   - Default color range:
     - Lower: `[20, 100, 100]`
     - Upper: `[35, 255, 255]`

3. **Mask Processing**
   - Creates a binary mask for yellow regions
   - Applies morphological operations to clean up the mask
   - Uses the mask to blend background and current frame

## Usage

1. Run the script:
   ```bash
   python invisibility_cloth.py
   ```

2. Keep the frame clear while the background is being captured
3. Once background capture is complete, enter the frame with a yellow cloth
4. Press 'q' to quit the application

## Features

- Real-time processing
- Adjustable color ranges for different lighting conditions
- Mirror flip display for easier positioning
- Morphological operations for smoother mask edges

## Tips

- Use a bright yellow cloth for best results
- Ensure consistent lighting
- Keep the camera stable
- Adjust the HSV values if detection is not optimal

## Limitations

- Works best with solid yellow colored cloth
- Sensitive to lighting conditions
- Requires a static background
- Camera must remain stationary

## License

This project is open source and available under the MIT License.