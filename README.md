EduGen -- AI Educational Content Development System
AI-Powered Educational Content Development
Technology Domain: Generative Artificial Intelligence | Agentic AI
Author: DHRUVU SS
Date: 11/12/2026
Project Overview
EduGen is an AI-powered educational content development system that helps prepare structured learning materials for a selected subject, topic, student level, and lesson duration.
The application coordinates specialized workflow stages using LangGraph and uses the Google Gemini API to generate lesson content, assessment questions, and an AI-based quality review. A Streamlit web interface allows users to configure a lesson, view the generated outputs, inspect agent execution logs, and download the study material.
EduGen is an educational prototype. Generated content and AI review should be checked by a qualified human before academic or classroom use.
Objectives
Create a curriculum plan with learning objectives and a time-allocated lesson structure.
Generate structured educational content appropriate to the selected student level.
Include explanations and practical examples in generated lessons.
Validate the presence of required lesson sections.
Generate five multiple-choice questions, each with four options, a correct answer, and an explanation.
Review the lesson and assessment for completeness, clarity, accuracy, suitability, and educational value.
Coordinate the workflow stages using LangGraph.
Provide a Streamlit interface to view and download the generated study material.
Main Features
1. Curriculum Planning Agent
Creates five learning objectives and a lesson structure based on the selected subject, topic, student level, and duration.
2. Content Creation Agent
Uses Google Gemini to generate a lesson with five sections: - Learning Objectives - Introduction - Main Content - Examples - Summary
3. Content Validator
Checks whether all five required lesson sections are present and reports any missing sections. This is a structural check, not an independent fact-check.
4. Assessment Agent
Generates exactly five multiple-choice questions. Each question contains four options, one correct answer, and an explanation.
5. Review Agent
Produces an AI-generated review containing a status, score from 0 to 100, strengths, issues, suggestions, and an overall message.
6. Streamlit Web Interface
Provides five tabs: - Curriculum - Learning Content - Assessment - AI Review - Agent Logs
Users can also download the generated study material as a text file.
Workflow
User enters the subject, topic, student level, and lesson duration.
The Curriculum Planning Agent creates learning objectives and a lesson structure.
The Content Creation Agent generates the lesson using Gemini.
The Content Validator checks the required lesson sections.
The Assessment Agent generates five MCQs.
The Review Agent evaluates the lesson and assessment.
Streamlit displays the results, execution logs, and downloadable study material.
LangGraph coordinates the stages through a shared workflow state.
Technology Stack
Technology                          Purpose
Python                              Core programming language and application logic
LangGraph                           State-based workflow orchestration
Google Gemini API (google-genai)  Lesson, assessment, and review generation
Streamlit                           Interactive web application
python-dotenv                       Loads environment variables
JSON                                Structured agent responses
Python unittest                   Automated testing
System Requirements
Python environment
Visual Studio Code or another Python-compatible editor
Terminal (PowerShell, Command Prompt, or similar)
Internet connection for Gemini API requests
A valid Google Gemini API key
Dependencies listed in requirements.txt
Installation and Setup
1. Clone the repository
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
Replace the URL with your own GitHub repository URL.
2. Create and activate a virtual environment (recommended)
Windows:
python -m venv venv
venv\Scripts\activate
macOS / Linux:
python3 -m venv venv
source venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Configure the Gemini API key
Create a local file named .env in the project root and add:
GEMINI_API_KEY=your_gemini_api_key_here
Replace the placeholder with your own API key.
Security: Never commit .env or publish your API key on GitHub. Add .env to .gitignore. If a key is accidentally exposed, revoke it and create a new one.
5. Run the application
streamlit run app.py
Open the local URL displayed in the terminal.
Run Automated Tests
From the project root, run:
python -m unittest discover -s tests -v
The supplied test execution completed 15 tests successfully (OK). These tests cover key input-validation and content-validation behaviour; they are not a measure of educational quality or live Gemini output accuracy.
Input Options
The application accepts: - Subject: the subject to prepare learning material for - Topic: the specific lesson topic - Student Level: Beginner, Intermediate, or Advanced - Lesson Duration: 10 to 180 minutes
Output
The generated study material includes: - Curriculum and learning objectives - Structured lesson content - Five MCQs with answers and explanations - AI-generated quality review - Agent execution logs
The application provides a downloadable text file named EduGen_Study_Material.txt.
Limitations
AI-generated information may contain errors, omissions, or unsuitable examples; human review is required.
The content validator checks section presence, not factual correctness.
The AI review score is not an independently validated educational measurement.
The application depends on Gemini API availability, internet access, and a valid API key.
The current version does not include user accounts, persistent lesson history, collaborative editing, or teacher approval workflows.
Automated tests do not fully evaluate live API responses or educational outcomes.
Future Enhancements
Add teacher editing and approval before generated material is distributed.
Support PDF and DOCX exports.
Store generated lessons and previous sessions.
Add more question formats, such as short-answer and fill-in-the-blank.
Support additional languages and subject-specific templates.
Improve schema validation and retry handling.
Evaluate generated material with educators and students.
Deploy the application securely with API-key management and usage monitoring.
References
LangChain -- LangGraph Documentation
Google AI for Developers -- Gemini API Documentation
Streamlit -- Documentation
Python Software Foundation -- Python Documentation
Python Software Foundation -- unittest Documentation
Developed by: DHRUVU SS
