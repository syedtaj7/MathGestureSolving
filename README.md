<a id="readme-top"></a>

<div align="center">

<a href="https://github.com/syedtaj7/MathGestureSolving"><img src="docs/readme/hero.svg" width="100%" alt="Math Gestures: Draw a math problem in the air. Gemini solves it."></a>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">&nbsp;<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV">&nbsp;<img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">&nbsp;<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">

Write *2 + 3 × 4* in the air with one finger, raise four fingers, and the answer appears beside the video.

[**Features**](#-features) · [**How it works**](#-how-it-works) · [**Quick start**](#-quick-start)

</div>

<img src="docs/readme/divider.svg" width="100%" alt="">

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### ☝️ Draw
Index finger up draws on a transparent canvas over the webcam feed.

</td>
<td width="50%" valign="top">

### 👍 Clear
Thumb up wipes the canvas.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🖐️ Solve
Four fingers up (no pinky) sends the drawing to Gemini.

</td>
<td width="50%" valign="top">

### 🧠 Gemini vision
Gemini 1.5 Flash reads the handwriting and solves the problem.

</td>
</tr>
</table>

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🧭 How it works

```mermaid
flowchart LR
  C[Webcam]:::a --> H[cvzone HandDetector]:::b
  H -->|index up| D[Draw on canvas]:::a
  H -->|thumb up| X[Clear]:::a
  H -->|four up| G[Gemini 1.5 Flash]:::b
  G --> A[Answer in Streamlit]:::a
  classDef a fill:#f472b622,stroke:#f472b6
  classDef b fill:#818cf822,stroke:#818cf8
```

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🚀 Quick start

```bash
git clone https://github.com/syedtaj7/MathGestureSolving
cd MathGestureSolving
pip install cvzone opencv-python mediapipe google-generativeai pillow streamlit numpy
streamlit run main.py
```

Put your own Gemini API key in `main.py` (or better, read it from an environment variable). `cv2.VideoCapture(1)` uses the second camera; change it to `0` for a built-in webcam.

<details>
<summary><b>📁 Project structure</b></summary>

<br>

```text
main.py    # Streamlit app
README.md
```

</details>

<details>
<summary><b>🧱 Tech stack</b></summary>

<br>

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV">
<img src="https://img.shields.io/badge/cvzone-555555?style=for-the-badge" alt="cvzone">
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
</p>

</details>


<img src="docs/readme/divider.svg" width="100%" alt="">

<div align="center">
<sub>Made by <a href="https://github.com/syedtaj7">@syedtaj7</a> · <a href="#readme-top">Back to top ↑</a></sub>
</div>
