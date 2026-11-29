# Geez Sign Language Recognizer

![Geez sign language recognition](geez%20sign%20language2.jpg)

A real-time machine learning project for recognizing a limited set of Ge'ez/Ethiopian sign-language gestures using a webcam. The project detects hand landmarks with MediaPipe, converts the landmarks into training features, and predicts the gesture with a scikit-learn classifier.

> The current implementation is a prototype and recognizes a small set of signs. It should not be considered a complete sign-language translation system.

## Features

- Webcam-based hand capture
- Hand landmark detection with MediaPipe
- Dataset collection through Jupyter notebooks
- Landmark preprocessing and dataset generation
- Random Forest gesture classification
- Real-time predictions in OpenCV
- Tkinter desktop application variants
- Ge'ez text rendering in the detection interface

## Recognized Classes

The labels currently defined in `labels.py` are:

| ID | Sign |
|---:|------|
| 0 | ሰላም |
| 1 | ሙኛ |
| 2 | ዕርቂ |
| 3 | ጫሪ |
| 4 | ለ |
| 5 | ሠ |
| 6 | ረ |
| 7 | ነ |
| 8 | ሀ |
| 9 | መ |
| 10 | ሰ |

Additional labels are prepared as comments in `labels.py` for future expansion.

## Project Structure

| File | Purpose |
|------|---------|
| `collect_image.ipynb` | Captures training images from a webcam |
| `create_dataset.ipynb` | Extracts hand landmarks and creates `data.pickle` |
| `train_model.ipynb` | Trains and evaluates the Random Forest model |
| `detect signs.ipynb` | Runs live sign recognition with OpenCV |
| `ditect sign 2.ipynb` | Alternative live recognition implementation |
| `desktop app SSL.ipynb` | Tkinter desktop recognition application |
| `desktop 2 SSL.ipynb` | Updated/alternative Tkinter desktop application |
| `random_forest_model.p` | Trained Random Forest model used by the detection notebooks |
| `model.p` | Additional saved model artifact |
| `data.pickle` | Processed hand-landmark and label data |
| `label_encoder.pickle` | Label encoder artifact |
| `labels.py` | Maps class numbers to Ge'ez labels |

## How It Works

1. A webcam image is captured with OpenCV.
2. MediaPipe Hands detects 21 landmarks for each visible hand.
3. Landmark coordinates are normalized and flattened into a feature vector.
4. A Random Forest classifier predicts the sign class.
5. The class ID is converted to a Ge'ez label and displayed over the webcam or desktop interface.

## Requirements

- Python 3.9 or later
- A webcam
- Jupyter Notebook or JupyterLab
- The following Python packages:

```text
opencv-python
mediapipe
numpy
scikit-learn
pillow
matplotlib
jupyter
```

Tkinter is usually included with standard Python installations on Windows. A Ge'ez-compatible font is provided in `geez/font.ttf`.

## Installation

Clone the repository:

```bash
git clone https://github.com/Biniam-Birhane/Geez-sign-language--recognizer-machine-learning-project.git
cd Geez-sign-language--recognizer-machine-learning-project
```

Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install the dependencies:

```bash
pip install opencv-python mediapipe numpy scikit-learn pillow matplotlib jupyter
```

Start Jupyter:

```bash
jupyter notebook
```

## Training a Model

Run the notebooks in the following order:

1. Open `collect_image.ipynb` and collect training images for each class.
2. Open `create_dataset.ipynb` to generate `data.pickle`.
3. Open `train_model.ipynb` to train the classifier and save the model.

The training notebook uses an 80/20 train-test split and reports accuracy on the test set.

> Keep the notebook working directory at the project root. The notebooks use paths such as `./data`, `./data.pickle`, and `./random_forest_model.p`.

## Running Recognition

Open and run `detect signs.ipynb` or `ditect sign 2.ipynb`. Allow the application to access your webcam.

- Press `q` to close the OpenCV window.
- Make sure only the intended hand is clearly visible.
- Perform gestures in a well-lit environment.
- Position your hand away from the face and busy backgrounds.

To try the desktop interface, open `desktop app SSL.ipynb` or `desktop 2 SSL.ipynb` and run all cells.

## Model Notes

- `train_model.ipynb` uses `RandomForestClassifier` from scikit-learn.
- The live notebooks load the trained artifact from `random_forest_model.p`.
- Recognition quality depends on dataset size, lighting, camera quality, hand orientation, and class variety.
- The included labels cover only a beginning subset of Ge'ez characters and words.
- The project has not yet been evaluated for signer-independent generalization or real-world accessibility use.

## Dataset

Raw data and model files are handled differently across notebooks:

- Collected images are intended to be stored under `./data/<class>/`.
- `create_dataset.ipynb` combines landmark features and labels into `data.pickle`.
- A few dataset directories and large media formats are excluded by `.gitignore`.

If you retrain the model, verify that the label numbering in `labels.py` matches the labels produced in `create_dataset.ipynb` and `train_model.ipynb`.

## Contributing

Contributions are welcome. Useful improvements include:

- Expanding the supported sign vocabulary
- Increasing dataset size and signer diversity
- Improving preprocessing and coordinate normalization
- Adding a single reusable Python application instead of multiple notebooks
- Reporting model accuracy, precision, recall, and confusion matrices
- Adding automated tests and a `requirements.txt`
- Improving the desktop interface

Please open an issue to discuss substantial changes before submitting a pull request.
