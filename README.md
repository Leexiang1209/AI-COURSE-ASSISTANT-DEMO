AI Course Assistant Demo（AI 課程助教示範）
Live demo: https://ai-course-assistant-demo-azsxz5asfrgiyvyt6x2y69.streamlit.app
A small retrieval-augmented generation (RAG) chatbot for course notes, built with Python and Streamlit. Students ask a question; the app first retrieves the most relevant passages from the course notes, then answers from those passages with the source shown. Questions outside the notes are declined rather than answered from guesswork.
一個用 Python + Streamlit 做的 RAG 課程助教示範：學生提問後，系統先從課堂筆記檢索相關段落，再根據段落生成附出處的回答；超出筆記範圍的問題會如實說明找不到，不亂答。
What it does
•  Retrieves relevant course-note passages before answering (the "R" in RAG)
•  Shows the source passage behind each answer, so students can verify it
•  Handles Traditional and Simplified Chinese questions (Chinese bigram matching)
•  Declines out-of-scope questions instead of hallucinating an answer
•  Sidebar lists the note topics covered, so the scope is clear at a glance
•  Runs without an API key (returns the retrieved passages directly); with OPENAI_API_KEY set in Streamlit secrets, an LLM generates the answer from the retrieved passages
Tech stack
•  Python
•  Streamlit (UI and deployment on Streamlit Community Cloud)
•  Chinese bigram retrieval over course notes
•  Optional OpenAI API for answer generation
Run locally
pip install -r requirements.txt
streamlit run app.py
About
Built by LI Xiang (Ricardo), MSc in Artificial Intelligence for Executive Professionals, The Education University of Hong Kong — exploring how RAG chatbots can support teaching and learning.
