# Stress-Detection-Through-Vocal-Feature-Analysis
AI-powered voice stress detection system that analyzes speech biomarkers such as pitch, jitter, shimmer, MFCC, and spectral features. Built with Streamlit for real-time recording, analysis, visualization, and personalized stress management recommendations.
Project Overview

Stress often affects vocal characteristics such as pitch variation, speech rate, jitter, shimmer, and spectral properties. This project analyzes these voice features to estimate stress levels.

The application records audio from the user, extracts more than 40 vocal biomarkers, and evaluates stress through a scoring algorithm. The results are displayed through interactive visualizations including gauges, charts, and feature tables.

Key Features

• Real-time voice recording
• Extraction of 40+ speech biomarkers
• Pitch, jitter, shimmer and MFCC analysis
• Stress score with risk classification (Low / Moderate / High)
• AI sensitivity control
• Interactive visual dashboards
• Personalized stress management recommendations
• Session history tracking
• Export analysis results to CSV and JSON

Technologies Used :

Programming Language :Python

Framework : Streamlit

Audio Processing :librosa

parselmouth (Praat integration)

scipy

Visualization

Plotly

Plotly Express

Data Handling

NumPy

Pandas

Audio Input

sounddevice

soundfile

System Workflow :

User records voice through the application.

Audio signal is captured and stored.

The system extracts vocal features such as:

Pitch statistics

Jitter and shimmer

Spectral features

MFCC coefficients

Energy and zero crossing rate

Features are processed using a stress scoring algorithm.

Stress level is categorized as: Low, Moderate, High

Results are displayed using interactive visualizations.

Installation :

Clone the repository

git clone https://github.com/yourusername/stress-detector.git
cd stress-detector

Install dependencies

pip install -r requirements.txt
Run the Application
streamlit run app.py

The application will open automatically in your browser.

Output :

The system provides:

Stress score percentage

Risk level classification

Confidence score

Voice quality score

Stress component visualization

Feature biomarker table

Session history

Applications :

• Mental health monitoring
• Workplace stress assessment
• Interview stress analysis
• Research in speech and emotion detection
• Wellness tracking systems
