# Baby Face Morph

Create beautiful smooth transition videos showing baby growth over time. This tool uses advanced facial landmark detection to automatically align, crop, and morph between baby photos, producing professional-quality videos that showcase your baby's development.

## Features

- **Automatic Facial Landmark Detection** - Uses MediaPipe to detect 478 precise facial points
- **Smart Rotation Alignment** - Automatically rotates faces based on eye positions for perfect alignment
- **Intelligent Cropping** - Crops and centers all faces with consistent padding
- **Smooth Morphing** - Uses Delaunay triangulation with smoothstep interpolation for natural transitions
- **Flexible Input** - Handles photos with different orientations, sizes, rotations, and backgrounds
- **High-Quality Output** - Generates smooth, professional-looking videos

## Installation

### Prerequisites

- Python 3.12 or higher
- pip package manager

### Setup

1. Clone or download this repository

2. Create a virtual environment (recommended):
```bash
python3.12 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Quick Start

1. **Prepare your photos:**
   - Place baby photos in the `input_images/` directory
   - Name them to sort chronologically (e.g., `001_day0.jpg`, `002_week1.jpg`, etc.)
   - Supported formats: JPG, PNG, BMP

2. **Run the script:**
```bash
python face_morph.py
```

3. **Find your video:**
   - Output will be saved to `output/baby_morph.mp4`

## Usage Examples

### Basic Usage
```bash
python face_morph.py
```

### Custom Output Path
```bash
python face_morph.py --output my_baby_video.mp4
```

### Slower Transitions (More Dramatic)
```bash
python face_morph.py --transition-frames 90 --hold-frames 45
```

### High Quality 1080p Output
```bash
python face_morph.py --size 1080 --fps 60
```

### Full Custom Configuration
```bash
python face_morph.py \
  --input my_photos \
  --output videos/baby_year1.mp4 \
  --fps 30 \
  --transition-frames 60 \
  --hold-frames 30 \
  --size 800
```

## Command-Line Options

| Option | Default | Description |
|--------|---------|-------------|
| `--input`, `-i` | `input_images` | Directory containing baby photos |
| `--output`, `-o` | `output/baby_morph.mp4` | Output video path |
| `--fps` | `30` | Video framerate (frames per second) |
| `--transition-frames` | `45` | Frames per transition (45 @ 30fps = 1.5 seconds) |
| `--hold-frames` | `20` | Frames to hold each photo (20 @ 30fps = 0.67 seconds) |
| `--size` | `800` | Output resolution in pixels (square video) |

## How It Works

The algorithm uses a sophisticated 6-step process:

### 1. Facial Landmark Detection
Uses MediaPipe Face Landmarker to detect 478 precise facial landmarks on each baby photo. Falls back to OpenCV Haar Cascade if MediaPipe is unavailable.

### 2. Rotation Alignment
Analyzes eye positions (landmarks 33, 133, 159, 145 for left eye and 362, 263, 386, 374 for right eye) to calculate face rotation angle. Rotates each image so all faces have eyes at the same horizontal level.

### 3. Cropping & Centralization
- Calculates face bounding box from landmarks
- Adds 30% padding around face for context
- Creates square crop centered on face
- Scales to consistent target size (default 800x800px)

### 4. Landmark Transformation
Transforms all 478 landmarks to match the aligned, cropped, and scaled coordinate space. Adds corner points for stable background morphing.

### 5. Smooth Morphing
- Computes Delaunay triangulation on facial landmarks
- Warps each triangle using affine transformations
- Uses smoothstep interpolation (`α² × (3 - 2α)`) for natural easing
- Blends warped images with anti-aliasing

### 6. Video Generation
Combines morphed frames with hold periods into a high-quality video showing continuous baby growth.

## Tips for Best Results

1. **Photo Quality** - Use clear, well-lit photos with visible faces
2. **Chronological Order** - Name files to sort by date (001.jpg, 002.jpg, etc.)
3. **Regular Intervals** - Weekly or bi-weekly photos create the smoothest progressions
4. **Face Visibility** - Ensure baby's face is clearly visible in each photo
5. **Variety OK** - Different orientations, distances, and backgrounds are automatically handled

## What Photos Work

The algorithm automatically handles:
- ✅ Different orientations (portrait/landscape)
- ✅ Different face sizes (close-ups and wider shots)
- ✅ Rotation and tilt (up to ±30°)
- ✅ Different backgrounds (automatically cropped out)
- ✅ Various lighting conditions

## Example Timeline

For a 12-month progression with weekly photos:
- 52 photos (weekly from birth to 1 year)
- 45 frames per transition = 1.5 seconds per transition
- 20 hold frames = 0.67 seconds per photo
- **Total video: ~1 minute 53 seconds**

## Troubleshooting

### "No face detected"
- Ensure baby's face is clearly visible
- Try photos with better lighting
- Avoid extreme angles or obstructions

### "Need at least 2 images"
- Add more photos to the input directory
- Check that files have supported extensions (.jpg, .png, .bmp)

### Video too fast/slow
- Adjust `--transition-frames` for transition speed
- Adjust `--hold-frames` for pause duration

### Low video quality
- Increase `--size` (try 1080 or 1920)
- Increase `--fps` (try 60)
- Use higher resolution source photos

## Technical Requirements

### Python Packages
- opencv-python >= 4.8.0
- numpy >= 1.24.0
- Pillow >= 10.0.0
- scipy >= 1.11.0
- imageio >= 2.31.0
- imageio-ffmpeg >= 0.4.9
- mediapipe >= 0.10.0

### System Requirements
- Python 3.12+
- 2GB+ RAM recommended
- Disk space for video output (~2-5MB per video)

## Project Structure

```
baby_face_morph/
├── face_morph.py          # Main script
├── requirements.txt       # Python dependencies
├── README.md             # This file
├── INSTRUCTIONS.md       # Detailed usage guide
├── input_images/         # Place your photos here
│   └── README.txt
├── output/               # Generated videos
├── models/               # Downloaded MediaPipe model (auto-created)
└── venv/                # Virtual environment (optional)
```

## License

Free to use for personal projects.

## Credits

Built with:
- [MediaPipe](https://google.github.io/mediapipe/) for facial landmark detection
- [OpenCV](https://opencv.org/) for image processing
- [SciPy](https://scipy.org/) for Delaunay triangulation
- [imageio](https://imageio.readthedocs.io/) for video generation
