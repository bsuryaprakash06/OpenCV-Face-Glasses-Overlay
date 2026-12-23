# OpenCV Face Glasses Overlay

A small notebook-based computer vision demo that positions a transparent glasses image over a face using OpenCV, NumPy, and image compositing. It demonstrates region-of-interest sizing and alpha-channel blending without a deep-learning model.

## Features

- Loads a face photo and transparent glasses PNG.
- Resizes and positions the glasses overlay to fit the detected face region.
- Uses the PNG alpha channel and masking to blend the overlay with the input.

## Demo

### Input and output

<img width="1090" height="524" alt="Face glasses overlay result" src="https://github.com/user-attachments/assets/eebab0d7-d6de-4724-94f7-c6660fb22292" />

## Requirements

Python 3.10 is used in the example environment. Create and activate a virtual environment, then install the notebook dependencies:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
python -m pip install opencv-python numpy matplotlib notebook ipykernel
```

## Run

```bash
git clone https://github.com/bsuryaprakash06/OpenCV-Face-Glasses-Overlay.git
cd OpenCV-Face-Glasses-Overlay
jupyter notebook SunGlassCV.ipynb
```

Run the notebook cells in order. It reads `Input-Image.jpg` and `Glass.png` from the repository root, so launch Jupyter from that directory.

## Repository contents

```text
.
├── Glass.png
├── Input-Image.jpg
├── SunGlassCV.ipynb
├── LICENSE
└── README.md
```

## Notes

The overlay placement is a lightweight image-processing demonstration; results depend on the input pose, face position, and glasses asset. It is not a face recognition system.

## License

See [LICENSE](LICENSE) for the terms applicable to this repository.
