# Pedestrian Detection Using YOLOv8

A deep learning project for detecting and localizing pedestrians in video using YOLOv8 and OpenCV.

## Project Overview

This project implements a pedestrian detection system that processes video frames, identifies people, and draws bounding boxes around detected pedestrians.

The project also evaluates detection performance using manually annotated ground-truth data.

## Technologies Used

- Python
- YOLOv8 (Ultralytics)
- OpenCV
- NumPy
- Pandas
- Matplotlib

## Features

- Pedestrian detection in video
- Real-time object localization using bounding boxes
- Video processing with OpenCV
- Evaluation using precision, recall, F1-score, and IoU
- Confidence threshold analysis

## Model Evaluation

The model was evaluated using different confidence thresholds:

| Confidence Threshold | Precision | Recall | F1-Score |
|---|---|---|---|
| 0.25 | 0.4878 | 0.4878 | 0.4878 |
| 0.35 | 0.5000 | 0.4390 | 0.4675 |
| 0.45 | 0.5161 | 0.3902 | 0.4444 |

These results are based on a manually evaluated test video and should not be interpreted as general real-world performance.

## Project Structure

```text
Pedestrian-Detection-YOLOv8/
├── Deep_Learning_Project.ipynb
├── README.md
├── ground_truth.json
├── detected_pedestrians.mp4
├── test_MJPG.avi
└── test_avc1.mp4
```

## How to Run

1. Clone the repository.
2. Install the required dependencies.
3. Open `Deep_Learning_Project.ipynb` in Jupyter Notebook.
4. Ensure the input video and YOLOv8 model are available.
5. Run the notebook cells to perform detection and evaluation.

## Future Improvements

- Improve detection accuracy in crowded scenes.
- Evaluate the model on a larger dataset.
- Optimize inference speed.
- Explore tracking multiple pedestrians across video frames.

## Author

Raul Gurbanov

