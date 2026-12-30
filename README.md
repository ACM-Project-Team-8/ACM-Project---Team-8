# WaveCheck: Student Burnout Check-in

WaveCheck is a web app that helps students check for signs of burnout. It was built by ACM Project Team 8 at UC Davis.

## How it works
1. The student answers seven questions about sleep, studying, screen time, exercise, exam pressure, social support and financial stress.
2. A machine learning model turns the answers into a burnout score.
3. If the student writes a journal entry, the Claude API scores it too.
4. The app combines the scores and shows Low, Elevated or High.
5. Students can also record their journal entry by voice, and the app suggests small next steps.

If a journal entry contains crisis language, the app shows support resources.

This is a student project, not a medical tool.

## Built with
Python, Streamlit, scikit-learn and the Claude API. We used AI coding tools during development.

## My part (Evelyn Mao)
I built the first version of the app, including the journal analysis and the code that combines the two scores. My teammates built the machine learning model and expanded the app into this second version, including voice input.

## Run it
```
git clone -b v2-demo https://github.com/ACM-Project-Team-8/ACM-Project---Team-8.git
cd ACM-Project---Team-8
pip install -r requirements.txt
streamlit run app.py
```
Journal analysis needs your own API key in `.streamlit/secrets.toml`:
```
ANTHROPIC_API_KEY = "your-key-here"
```
