# Camera Lens Detection

This project uses a YOLOv8 model to detect camera lenses, phones, and stickers in real-time from a webcam feed.

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repository.git
   cd your-repository
   ```

2. **Install the required dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

To run the real-time detection, execute the `main.py` script:
```bash
python main.py
```
This will open a window displaying the webcam feed with bounding boxes around detected objects. Press 'q' to quit.

## Dataset

The model was trained on a custom dataset from Roboflow, which can be found [here](https://universe.roboflow.com/daftenp/camera-lens-detection/dataset/7).

The dataset consists of 4 classes:
- `lens_back`
- `phone`
- `removed_sticker`
- `sticker`

The dataset is organized into `train`, `valid`, and `test` sets, with corresponding image and label files.

## Authors

*   **Main Author:** Roshan Laharwani
*   **Collaborator:** Premchand Yadav
