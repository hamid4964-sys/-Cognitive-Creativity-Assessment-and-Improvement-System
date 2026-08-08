# Cognitive Creativity Assessment System

A scientific tool for measuring individual creativity through real cognitive performance tasks and providing evidence-based improvement recommendations.  
The system uses a machine learning model that improves over time with new user data.

---

## About the Project

This application is based on the **CPAC scale** (Cognitive Processes Associated with Creativity – Miller, 2009) and findings from the research study:

> *Examining the relationship between cognitive resilience and creativity among students of a studied military university*

### Creativity Components Assessed

| Component | Description |
|---------|-------------|
| **Idea Generation** | Ability to produce a large number of diverse ideas |
| **Mental Imagery** | Ability to form vivid, multi-sensory mental images |
| **Creative Flow** | Experience of being fully immersed and in a state of flow |
| **Analogical / Metaphorical Thinking** | Ability to find meaningful connections between unrelated concepts |
| **Idea Manipulation** | Ability to modify and restructure existing ideas |
| **Incubation** | Unconscious processing of a problem after stepping away from it |

---

## Key Features

- Real performance-based cognitive tasks (instead of pure self-report questionnaires)
- Machine learning model (**Random Forest Regressor**) that predicts an overall creativity score
- Continuous learning: user results are saved and used to retrain the model
- Evidence-based recommendations for improving each creativity component
- Two versions available:
  - **Streamlit web version** (recommended – modern and easy to share)
  - **Desktop version** (CustomTkinter) – can be converted to a standalone `.exe` file

---

## Tech Stack

- Python 3.8+
- Streamlit (web version)
- CustomTkinter (desktop version)
- Scikit-learn
- Pandas & NumPy
- Joblib

---

## Installation & Usage

### Requirements
```bash
pip install streamlit customtkinter scikit-learn pandas numpy joblib scipy
```

### 1. Run the Streamlit version (recommended)
```bash
streamlit run app.py
```
Then open your browser at:
```
http://localhost:8501
```

### 2. Run the Desktop version
```bash
python creativity_desktop.py
```

### 3. Convert Desktop version to standalone .exe
```bash
pip install pyinstaller
pyinstaller --onefile --windowed --name "CreativityAssessment" creativity_desktop.py
```
The executable will be created in the `dist` folder and can run without installing Python.

---

## How to Use

1. Launch the application.
2. Complete the performance tasks in order:
   - Idea Generation (Alternate Uses Task)
   - Analogical Thinking
   - Idea Manipulation (SCAMPER technique)
   - Mental Imagery
   - Flow & Incubation assessment
3. View your scores for each component and the overall predicted creativity score.
4. Receive scientific recommendations based on your weaker areas.
5. Your results are automatically saved so the model can improve in future runs.

---

## Machine Learning Capability

- Every completed assessment is stored in `creativity_data.csv`.
- On the next run, the model is retrained on all accumulated data.
- The more users complete the test, the more accurate the model becomes.

**Note:** Recommendations are currently based on a curated set of scientific findings (offline).  
Online retrieval and automatic updating of recommendations from scientific sources is planned as a future enhancement.

---

## Scientific Sources for Recommendations

Recommendations are derived from peer-reviewed research and established creativity literature, including:

- CPAC Scale (Miller, 2009)
- Stanford University research on walking and creativity
- Scientific American studies on incubation and sleep
- Project Zero – Harvard Graduate School of Education (Creative Comparisons)
- Research on Flow states
- Meta-analyses on creativity enhancement methods

---

## Project Structure

```
├── app.py                     # Streamlit web version
├── creativity_desktop.py      # Desktop version
├── creativity_data.csv        # Stored user data (created after first run)
├── creativity_model.joblib    # Trained model
└── README.md
```

---

## Important Notes

- The application works fully offline by default.
- Results are stored locally on the machine running the app.
- For school or classroom use, the `.exe` version is recommended.
- For remote access, tools such as ngrok can be used with the Streamlit version.

---

## Future Plans

- Online retrieval of up-to-date scientific recommendations
- Improved scoring with natural language processing
- User progress tracking over time
- Multi-language support

---

## Contributing

Suggestions, bug reports, and contributions are welcome.

---

**Goal:** Provide a practical, science-based tool for assessing and improving individual creativity using cognitive science and machine learning.
