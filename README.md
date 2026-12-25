# Sahayak AI (सहायक AI)
### Intent-Aware Personal Accessibility Copilot

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688.svg)](https://fastapi.tiangolo.com)
[![Flutter](https://img.shields.io/badge/Mobile-Flutter%203.24-02569B.svg)](https://flutter.dev)

Sahayak AI is a student team hackathon prototype designed to assist people with disabilities in interacting with documents and forms.

**Project status:** Run locally during development; not publicly deployed. The feature descriptions below reflect the team's documented prototype scope, not independently verified end-to-end test results.

---

## 🌟 The Core Innovation: The Accessibility Twin

The **Accessibility Twin** is a dynamic, software-defined profile describing how a user prefers and needs to interact with digital information and physical tasks.

### Ethical Guarantee:
* The Accessibility Twin is **NOT a medical profile** and **MUST NOT diagnose a disability**.
* It models **functional interaction preferences** rather than clinical pathology (e.g., *"prefers voice over typing"*, *"benefits from high contrast yellow-on-black"*, *"requires one-step-at-a-time task linearization"*).

---

## 🔄 The 7-Stage Intent-Aware Task Pipeline

Every user request flows through Sahayak's unified 7-stage architectural pipeline:

```mermaid
graph TD
    A["1. UNDERSTAND USER<br/>(Accessibility Twin Profile)"] --> B["2. UNDERSTAND TASK<br/>('What is the user trying to accomplish?')"]
    B --> C["3. DETECT BARRIERS<br/>(Visual, Motor, Cognitive, Language, Literacy)"]
    C --> D["4. COMPILE ACCESSIBLE TASK FLOW<br/>(Linearize & customize presentation)"]
    D --> E["5. ASSIST<br/>(Voice, OCR, Large UI, ISL, Haptics, Simplification)"]
    E --> F["6. VERIFY<br/>('Did the user complete the task?')"]
    F --> G["7. LEARN & HEATMAP<br/>(Proactive adaptation & interaction heatmap)"]
    G -.-> A
```

---

---

## Prototype Demonstrations

The team documented the following core demo workflows:

- Document reading: OCR-based extraction and simplified Hindi/English summaries.
- Guided form completion: field extraction, step-by-step prompts and basic input validation.
- Accessibility preferences: interaction profiles and adapted presentation.

## Current Limitations

Sign-language recognition is experimental and limited to a small gesture set. Directional object finding is a mock/demo capability, not verified live object detection. Android packaging is incomplete. These are not advertised as finished features. Full end-to-end functionality, accessibility compliance and production readiness have not been independently verified.

---

## 🏗️ Monorepo Architecture

```
sahayak-ai/
│
├── mobile/                  # Flutter Android Mobile App (Material 3)
│   ├── lib/
│   │   ├── models/          # AccessibilityTwin, TaskFlow, Verification models
│   │   ├── screens/         # Home, CompleteForm, ReadDocument, SignTalk, See, Insights, Profile
│   │   ├── services/        # ApiService, HapticsService
│   │   └── theme/           # Standard and high-contrast themes
│   └── pubspec.yaml
│
├── backend/                 # FastAPI Asynchronous Orchestrator
│   ├── main.py              # Normalized REST routes (/api/v1/...)
│   ├── config.py            # Environment configuration
│   └── venv/                # Dedicated Python virtual environment
│
├── ai/                      # Domain AI Engines & Adapters
│   ├── accessibility/       # AccessibilityTwin service
│   ├── intent/              # Intent classification engine
│   ├── barrier/             # Barrier detection rule engine
│   ├── task/                # Task state engine
│   ├── compiler/            # Accessible task flow compiler
│   ├── assistance/          # Multi-capability assistance orchestrator
│   ├── verification/        # Completion verification service
│   ├── learning/            # Telemetry & Accessibility Heatmap
│   ├── vision/              # Directional finder & spatial guidance
│   ├── ocr/                 # Document understanding & text extraction
│   ├── scene/               # SceneFusion (associating text with objects)
│   └── isl/                 # Indian Sign Language MediaPipe classifier
│
├── shared/
│   └── schemas/             # Normalized Pydantic models
│
├── docs/                    # Architecture, Audit & Demo specifications
│   ├── ARCHITECTURE.md
│   ├── REPOSITORY_AUDIT.md
│   ├── API.md
│   ├── ACCESSIBILITY_TWIN.md
│   ├── TASK_PIPELINE.md
│   ├── DEMO_FLOW.md
│   └── TEAM_WORKFLOW.md
│
├── scripts/                 # run_backend.sh, run_mobile.sh
├── .env.example
├── .gitignore
├── THIRD_PARTY_LICENSES.md
└── LICENSE
```

---

## 🚀 Quickstart & Execution Guide

### 1. Launch FastAPI Backend
```bash
# Navigate to project root
cd Sahayak-AI

# Start backend using the virtual environment
python -m venv backend/venv
source backend/venv/bin/activate
pip install -r requirements.txt
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```
Test health check:
```bash
curl http://127.0.0.1:8000/api/v1/health
```

### 2. Launch Flutter Application
```bash
cd mobile

# Ensure Flutter is in your PATH
# Add your local Flutter SDK bin directory to PATH if needed

# Run tests
flutter test

# Run application on connected device or Chrome
flutter run -d chrome
# or for Android device:
# flutter run
```

---

## 👥 Core Contributors & Team

- **Yashika Pundir** — *Web Frontend Lead & AI Camera Interface Architect*
- **Satvik Sharma** — *Project Lead, Backend Systems & Flutter Mobile Developer*
- **Varanka** — *AI Lead & Machine Learning Engineer*

---

## 📜 Licenses & Attribution

Sahayak AI is licensed under the **MIT License**. Third-party components adapted from audited repositories (`VisualAid`, `ISL-Interpreter`, `SightBuddy`, `SightAssist`) are credited under their respective MIT/Apache-2.0 licenses in [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md).