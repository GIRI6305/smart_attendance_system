# Smart Attendance System — Face Recognition

A Streamlit-based attendance demo that registers people from webcam images, generates face encodings, recognises known faces from a live camera feed, and appends attendance timestamps to a CSV file.

## Features in the current code

- Register a person by capturing up to 20 webcam frames.
- Generate face encodings from images stored in `dataset/`.
- Recognise faces in a live webcam feed using the `face_recognition` library.
- Append recognised names and timestamps to `attendance.csv`.
- Use a Streamlit interface to trigger capture, training, recognition, view records, and download the CSV.

## Workflow

1. Start the Streamlit app.
2. Enter a name and use **Capture Faces** to collect sample images.
3. Select **Train Model** to generate `encodings.pkl` from the images in `dataset/`.
4. Select **Start Recognition** to open the webcam recognition process.
5. Recognised names and timestamps are appended to `attendance.csv`.

## Requirements

- Python 3
- Webcam
- The packages in `requirements.txt`
- `face_recognition` and its native dependency (`dlib`); installation can require platform-specific build tools.

## Setup

```bash
git clone https://github.com/GIRI6305/smart_attendance_system.git
cd smart_attendance_system
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If `face-recognition` fails to install, install the required compiler/CMake tools and `dlib` for your operating system, then retry. Camera access must be enabled for the terminal or Python process.

## Run the application

```bash
streamlit run app.py
```

The app launches in your browser. The capture and recognition scripts use the local webcam. The current scripts select OpenCV's AVFoundation camera backend, which is intended for macOS; other operating systems may require a different camera backend.

## Files

```text
smart_attendance_system/
├── app.py                 # Streamlit interface
├── capture_faces.py       # Webcam image capture
├── train_model.py         # Face-encoding generation
├── recognize_faces.py    # Live face matching and attendance logging
├── dataset/               # Captured face images (local data)
├── encodings.pkl          # Generated face encodings (local artifact)
├── attendance.csv         # Attendance records (local data)
└── README.md
```

## Important security and privacy notes

- The current Streamlit code contains a hard-coded demo username/password check. It is not secure authentication and must be replaced before deployment or use with real records.
- Face images, face encodings, and attendance logs are sensitive personal data. Do not commit real people's biometric images, `encodings.pkl`, or attendance records to a public repository. Keep real data local and obtain informed consent.
- The current recognition loop can append repeated attendance rows while the same person remains in view; it does not implement a per-person cooldown or duplicate check.
- This is an educational prototype, not a production attendance or identity-verification system.
