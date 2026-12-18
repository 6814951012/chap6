# Chapter 6: AI Image Recognition

## Student information

- Name: **[Fill in your full name]**
- Student ID: **6814951012**

## AI model

The webcam demo in `fashion.py` uses the **YOLOS Fashionpedia** object detection model, [`valentinafeve/yolos-fashionpedia`](https://huggingface.co/valentinafeve/yolos-fashionpedia), loaded through Hugging Face Transformers. The model detects clothing items in camera frames and draws a label and confidence score around each detected item.

## Project files

- `fashion.py` — Python webcam clothing detection demo.
- `mobilenet.html` — browser based image classification demo.
- `index.html`, `cars.html`, `cars.json` — car showcase pages and sample data.
- `requirements.txt` — Python packages required by `fashion.py`.

## Setup and run (Windows PowerShell)

Open PowerShell in this folder (`ch6`) and run:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python .\fashion.py
```

Allow camera access if Windows asks. The first run downloads the model from Hugging Face and needs an internet connection. Press **q** in the video window to quit. A webcam is required for `fashion.py`.

To run a browser demo, open `mobilenet.html` in a modern browser and allow camera access when prompted. Internet access may be required to load its external libraries or model.

## Screenshots / demo

Add a screenshot showing the running application in `screenshots/` and link it here before submission. No screenshot was present in the project folder when this README was prepared.

<!-- After adding a screenshot, uncomment and update this line:
![Application demo](screenshots/demo.png)
-->
# chap6
