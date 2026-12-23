# AI-COURSE-ASSISTANT-DEMO
demo
# AI 課程助教示範（RAG Chatbot）

一個可上線的教學示範應用：學生提問，系統先從課堂筆記檢索相關段落（RAG 的 retrieval），再生成附出處的回答。無 API key 也能運作（直接回傳檢索到的筆記段落）；在 Streamlit secrets 設定 `OPENAI_API_KEY` 後，會用 LLM 根據筆記生成回答。

## 本地運行
```bash
pip install -r requirements.txt
streamlit run app.py
```

## 免費上線（Streamlit Community Cloud，約 10 分鐘）
1. 把 `app.py` 和 `requirements.txt` 上傳到一個公開 GitHub repo（例如 `ai-course-assistant-demo`）。
2. 到 https://share.streamlit.io 用 GitHub 登入，點 "New app"，選該 repo，Main file path 填 `app.py`，Deploy。
3. 部署完成會得到 `https://<app-name>.streamlit.app` 連結——這就是申請時附的「已上線應用連結」。
4. （可選）在 app 的 Settings → Secrets 加 `OPENAI_API_KEY = "sk-..."`，回答會變成 LLM 生成版。注意 key 不要寫進代碼或提交到 GitHub。

## 申請 Edcosys 時怎麼寫
- 附上線連結 + GitHub repo 連結
- 一句話說明：這是 RAG 課程助教示範，檢索課堂筆記後生成附出處回答，用 Python + Streamlit 部署
- 最好先自己點開連結測試一次，截一張圖備用（對方也接受截圖）
