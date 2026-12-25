# SnapClass – AI Attendance System

A Streamlit app that marks classroom attendance using face recognition or voice identification.

**Live app:** https://snapclass-ai-attendance-faster.streamlit.app/  
**Landing page:** https://snap-class-ai-landing-page.vercel.app/

## Features

**Teachers**
- Register and log in (passwords hashed with bcrypt)
- Create subjects and share them by link or QR code
- Mark attendance from several classroom photos (camera or upload) or a voice recording
- Review results, then save or discard them
- View present and total counts for each class session

**Students**
- Log in with Face ID, or register a new profile
- Optionally enroll a voice sample for voice attendance
- Join subjects by code or QR link, or unenroll
- View total and attended classes per subject

## How It Works

- **Face:** dlib produces a 128-dimensional embedding for each detected face. A linear SVM suggests the closest student, and the match is accepted only if the embedding distance is 0.6 or less.
- **Voice:** the recording is split on silence, each segment is embedded with Resemblyzer and compared with enrolled voices (similarity threshold 0.65). Segments under half a second are skipped.

## Tech Stack

Python, Streamlit, dlib, scikit-learn, Resemblyzer, librosa, Supabase, bcrypt, segno

## Project Structure

```text
app.py
src/
├── components/   # dialogs and UI parts
├── database/     # Supabase client and queries
├── pipelines/    # face and voice recognition
├── screens/      # home, teacher, student
└── ui/           # layout and styling
```

## Setup

```bash
git clone https://github.com/sravanbudde/SnapClass-AI-Attendance.git
cd SnapClass-AI-Attendance
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

System packages (Linux) are listed in `packages.txt`.

Create `.streamlit/secrets.toml`:

```toml
SUPABASE_URL = "your-supabase-project-url"
SUPABASE_SECRET_KEY = "your-supabase-secret-key"
```

### Database

Create these tables in Supabase:

| Table | Columns used by the app |
|---|---|
| `teachers` | `teacher_id`, `username`, `password`, `name` |
| `students` | `student_id`, `name`, `face_embedding`, `voice_embedding` |
| `subjects` | `subject_id`, `subject_code`, `name`, `section`, `teacher_id` |
| `subject_students` | `student_id`, `subject_id` |
| `attendance_logs` | `student_id`, `subject_id`, `timestamp`, `is_present` |

### Run

```bash
streamlit run app.py
```

The QR/share link uses a fixed domain. Change `app_domain` in `src/components/dialog_share_subject.py` to your own deployment.

## Privacy

Face and voice data are sensitive. Use this only with the consent of those enrolled.

## Author

**Sravan Kumar Budde** – [@sravanbudde](https://github.com/sravanbudde)
