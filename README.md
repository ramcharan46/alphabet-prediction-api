# Alphabet Prediction API — PRO-C125

A Flask endpoint accepts a handwritten character image as the multipart field `alphabet` at `POST /predict_alphabet`. The classifier loads bundled arrays and labels and uses logistic regression.

## Setup and usage

Use Python 3 and run commands from the repository root. A virtual environment keeps the project dependencies isolated.

Current preprocessing produces a 28 × 28 image but attempts a 660-element reshape. Align the prediction input with the trained features and update the Pillow resampling constant if needed.

```sh
python -m pip install flask numpy pandas scikit-learn pillow
python app.py
```

## Repository contents

- [app.py](app.py)
- [classifier.py](classifier.py)
- [h.png](h.png)
- [image.npz](image.npz)
- [labels.csv](labels.csv)
