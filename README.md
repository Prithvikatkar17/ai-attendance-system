# AI Attendance System

An AI-assisted classroom attendance application built with Streamlit. It supports face recognition for student login and attendance, optional voice profiles for voice-based attendance, subject enrollment, and attendance records.

## Features

- Face login and registration using dlib face embeddings and an SVM classifier.
- Optional voice enrollment and classroom voice-attendance analysis using Resemblyzer.
- Teacher registration and login with bcrypt password hashing.
- Subject creation, join codes, student enrollment, and unenrollment.
- Attendance capture from one or more classroom photos.
- Attendance results and historical records stored in Supabase.

## Tech Stack

- **Application:** Streamlit
- **Database:** Supabase
- **Face recognition:** dlib, `face_recognition_models`, scikit-learn
- **Voice recognition:** Librosa, Resemblyzer
- **Data and imaging:** NumPy, Pandas, Pillow
- **Password security:** bcrypt
- **QR and share links:** Segno

## Prerequisites

- Python 3.11
- A Supabase project
- A camera for face registration and attendance
- A microphone for optional voice enrollment and voice attendance
- For a local Linux environment: `cmake`, `build-essential`, FFmpeg, `libsndfile1`, BLAS/LAPACK, and X11/GTK libraries

The included `packages.txt` contains the system packages used by the development container and Streamlit Cloud deployment.

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Prithvikatkar17/ai-attendance-system.git
   cd ai-attendance-system
   ```

2. Create and activate a virtual environment:

   ```bash
   python3.11 -m venv .venv
   source .venv/bin/activate
   ```

3. Install the Python dependencies:

   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

   The pinned dlib wheel and PyTorch package in `requirements.txt` target Linux on Python 3.11. Other platforms may need a compatible wheel or a locally built dlib installation.

4. Configure Supabase:

   Create `.streamlit/secrets.toml` and add:

   ```toml
   SUPABASE_URL = "https://your-project.supabase.co"
   SUPABASE_KEY = "your-supabase-key"
   ```

   Do not commit secrets. The `.streamlit/` directory is already ignored by Git.

   The application expects Supabase tables and relationships for:

   - `teachers`
   - `students`
   - `subjects`
   - `subject_students`
   - `attendance_logs`

   Ensure the tables include the fields referenced by `src/database/db.py`, including teacher and subject IDs, student face/voice embeddings, subject codes, enrollment relationships, and attendance timestamps/presence flags.

5. Start the application:

   ```bash
   streamlit run app.py
   ```

   Open the local URL shown by Streamlit, typically `http://localhost:8501`.

## Project Structure

- `app.py` - Streamlit entry point and screen routing.
- `src/screens/` - Home, student, and teacher views.
- `src/components/` - Dialogs, cards, layout, header, and footer components.
- `src/database/` - Supabase configuration and database operations.
- `src/pipelines/` - Face and voice processing pipelines.
- `src/ui/` - Shared layout and styling.

## Deployment

The repository includes a Streamlit Codespaces/dev container configuration and `packages.txt` for system dependencies. When deploying to Streamlit Community Cloud or another Linux host, configure `SUPABASE_URL` and `SUPABASE_KEY` with the platform's secret-management mechanism and provide the dependencies from `packages.txt` and `requirements.txt`.
