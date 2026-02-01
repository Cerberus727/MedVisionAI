🩺 MedVision-AI
Advanced Medical Image Analysis & Clinical Decision Support System










📌 Overview

MedVision=
Advanced Medical Image Analysis & Clinical Decision Support System










📌 Overview

MediCure-AI is an AI-powered medical image analysis system designed to assist healthcare professionals by providing fast, explainable, and evidence-aware insights from radiological images.

The system combines:

Fine-tuned YOLO Nano segmentation models for medical image detection

Google Gemini AI for contextual medical interpretation

A secure Flask-based web interface for real-time analysis and reporting

⚠️ This system acts as a clinical decision-support tool and does not replace professional medical diagnosis.

✨ Key Features

Multi-Organ Image Analysis
Liver, Brain MRI, Eye, Kidney, and Lung imaging support

Real-Time Detection & Segmentation
Bounding boxes, confidence scores, and visual overlays

AI-Generated Clinical Insights
Gemini AI provides structured, explainable interpretations

Automated PDF Medical Reports
Includes findings, confidence levels, and recommendations

Pseudo-Color Visualization
Enhanced contrast for anomaly highlighting

Multi-Model Batch Processing
Run multiple YOLO models on a single image

Secure File Handling
Strict upload validation and controlled processing

🧠 Supported Medical Use Cases
🫀 Liver

Tumor detection

Liver tissue assessment

🧠 Brain MRI

Tumor segmentation

Structural anomaly detection

👁️ Eye

Cataract

Diabetic Retinopathy

Glaucoma

Normal classification

🫘 Kidney

Kidney stone detection

🫁 Lung

Tumor / cancer region detection

🏗️ System Architecture
Processing Workflow
Upload Image
   ↓
Validation & Preprocessing
   ↓
Model Selection (Single / Multi-Model)
   ↓
YOLO Segmentation & Detection
   ↓
Visualization & Pseudo-Coloring
   ↓
Gemini AI Interpretation
   ↓
PDF Report Generation
   ↓
Results Returned to User

🧩 Model Inventory
Organ	Model File
Liver	liver_tumour.pt
Brain MRI	brain_mri.pt
Eye	eye.pt
Kidney	kidney.pt
Lung	lung_cancer.pt
🛠️ Technologies Used

Python – Core development

Flask – Web framework

YOLO (Ultralytics) – Medical object detection & segmentation

OpenCV – Image processing & visualization

Google Gemini AI – Medical reasoning & report generation

NumPy – Numerical processing

ReportLab – PDF generation

dotenv – Secure environment configuration

📂 Project Structure
medicure-ai/
│
├── app.py                 # Main Flask application
├── models/                # YOLO model files
├── static/
│   └── uploads/           # Uploaded & processed images
├── templates/
│   └── index.html         # Web UI
├── requirements.txt
├── .env                   # API keys
└── README.md

⚙️ Installation
Prerequisites

Python 3.8+

pip

CUDA GPU (optional, recommended)

Setup
git clone https://github.com/kknani24/medicure-ai-.git
cd medicure-ai
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

Environment Variables

Create .env:

GEMINI_API_KEY=your_api_key_here

🚀 Usage
Start Server
python app.py


Access:

http://localhost:5000

API Endpoint

POST /detect

Parameters

file – Medical image (PNG/JPG/JPEG)

model (optional) – liver | brain_mri | eye | kidney | lung

Response

{
  "message": "Detection completed",
  "detections": {...},
  "gemini_response": "Clinical interpretation...",
  "pdf_report": "/static/uploads/report.pdf"
}

🧪 Intended Use & Limitations

✔ Clinical decision support
✔ Educational & research use
❌ Not for autonomous diagnosis
❌ Not clinically validated yet

🔐 Medical Disclaimer

This system is intended to assist healthcare professionals and must not be used as a substitute for medical diagnosis or treatment. All outputs should be reviewed by qualified clinicians.

🤝 Contributing

Contributions are welcome:

Add new medical models

Improve detection accuracy

Optimize performance

Enhance UI/UX

Improve documentation

📄 License

MIT License

⭐ Why This Project Stands Out

Multi-model medical AI system

Real clinical workflows

Safety-aware design

Explainable AI outputs

Strong foundation for research or startups-AI is an AI-powered medical image analysis system designed to assist healthcare professionals by providing fast, explainable, and evidence-aware insights from radiological images.

The system combines:

Fine-tuned YOLO Nano segmentation models for medical image detection

Google Gemini AI for contextual medical interpretation

A secure Flask-based web interface for real-time analysis and reporting

⚠️ This system acts as a clinical decision-support tool and does not replace professional medical diagnosis.

✨ Key Features

Multi-Organ Image Analysis
Liver, Brain MRI, Eye, Kidney, and Lung imaging support

Real-Time Detection & Segmentation
Bounding boxes, confidence scores, and visual overlays

AI-Generated Clinical Insights
Gemini AI provides structured, explainable interpretations

Automated PDF Medical Reports
Includes findings, confidence levels, and recommendations

Pseudo-Color Visualization
Enhanced contrast for anomaly highlighting

Multi-Model Batch Processing
Run multiple YOLO models on a single image

Secure File Handling
Strict upload validation and controlled processing

🧠 Supported Medical Use Cases
🫀 Liver

Tumor detection

Liver tissue assessment

🧠 Brain MRI

Tumor segmentation

Structural anomaly detection

👁️ Eye

Cataract

Diabetic Retinopathy

Glaucoma

Normal classification

🫘 Kidney

Kidney stone detection

🫁 Lung

Tumor / cancer region detection

🏗️ System Architecture
Processing Workflow
Upload Image
   ↓
Validation & Preprocessing
   ↓
Model Selection (Single / Multi-Model)
   ↓
YOLO Segmentation & Detection
   ↓
Visualization & Pseudo-Coloring
   ↓
Gemini AI Interpretation
   ↓
PDF Report Generation
   ↓
Results Returned to User

🧩 Model Inventory
Organ	Model File
Liver	liver_tumour.pt
Brain MRI	brain_mri.pt
Eye	eye.pt
Kidney	kidney.pt
Lung	lung_cancer.pt
🛠️ Technologies Used

Python – Core development

Flask – Web framework

YOLO (Ultralytics) – Medical object detection & segmentation

OpenCV – Image processing & visualization

Google Gemini AI – Medical reasoning & report generation

NumPy – Numerical processing

ReportLab – PDF generation

dotenv – Secure environment configuration

📂 Project Structure
medicure-ai/
│
├── app.py                 # Main Flask application
├── models/                # YOLO model files
├── static/
│   └── uploads/           # Uploaded & processed images
├── templates/
│   └── index.html         # Web UI
├── requirements.txt
├── .env                   # API keys
└── README.md

⚙️ Installation
Prerequisites

Python 3.8+

pip

CUDA GPU (optional, recommended)

Setup
clone the rep
cd medvision
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

Environment Variables

Create .env:

GEMINI_API_KEY=your_api_key_here

🚀 Usage
Start Server
python app.py


Access:

http://localhost:5000

API Endpoint

POST /detect

Parameters

file – Medical image (PNG/JPG/JPEG)

model (optional) – liver | brain_mri | eye | kidney | lung

Response

{
  "message": "Detection completed",
  "detections": {...},
  "gemini_response": "Clinical interpretation...",
  "pdf_report": "/static/uploads/report.pdf"
}

🧪 Intended Use & Limitations

✔ Clinical decision support
✔ Educational & research use
❌ Not for autonomous diagnosis
❌ Not clinically validated yet

🔐 Medical Disclaimer

This system is intended to assist healthcare professionals and must not be used as a substitute for medical diagnosis or treatment. All outputs should be reviewed by qualified clinicians.

🤝 Contributing

Contributions are welcome:

Add new medical models

Improve detection accuracy

Optimize performance

Enhance UI/UX

Improve documentation

📄 License

MIT License

⭐ Why This Project Stands Out

Multi-model medical AI system

Real clinical workflows

Safety-aware design

Explainable AI outputs

Strong foundation for research or startups

