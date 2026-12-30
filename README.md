# CV People Line Counter

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-00C853?logo=github)](https://tanayprobo.github.io/cv-people-line-counter/)

> **Tripwire IN/OUT crossing counter powered by MOG2 foreground segmentation.**

Category: **Motion, Tracking & Physics**

## Features

- Virtual vertical tripwire dividing frame into entry and exit zones
- Detects directional crossings with hysteresis to avoid double counting
- Live IN / OUT / NET occupancy HUD overlay


## Live Web Deployment

Run directly in your browser (webcam, image upload, or built-in animated demo — zero install):

👉 **https://tanayprobo.github.io/cv-people-line-counter/**

## Installation

```bash
git clone https://github.com/tanayProbo/cv-people-line-counter.git
cd cv-people-line-counter
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- `r`: Reset counters
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
