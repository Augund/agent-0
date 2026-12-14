# Private Review Assistant

A local AI-powered study assistant that can read your course materials
(PDF, DOCX, PPTX, TXT) and help you review them.

The project ships in two flavors:

- **`agent.py`** — terminal (CLI) version. Runs directly.
- **`desktop.py`** — desktop version. Opens a native window that wraps a
  Streamlit web app (`app.py`).

---

## Prerequisites

- Windows (the commands below use Windows paths)
- Python 3.10+ installed and available on `PATH`
- A valid OpenAI-compatible API key (or any service that exposes the
  OpenAI Chat Completions API)

Check Python:

```powershell
python --version
```

---

## 1. Create and activate a virtual environment

From the project root (the folder that contains `agent.py` and `desktop.py`):

```powershell
python -m venv .venv
.venv\Scripts\activate
```

After activation your prompt should start with `(.venv)`.

> If `.venv` already exists you can skip the first line. If you see
> "系统找不到指定的路径" / "The system cannot find the path specified",
> make sure you are in the correct project folder and that `.venv` really
> exists there.

---

## 2. Install dependencies

With the virtual environment activated:

```powershell
.venv\Scripts\pip install openai python-dotenv pypdf python-docx python-pptx pywebview streamlit pyinstaller
```

What each package is for:

| Package          | Used by              | Purpose                                   |
|------------------|----------------------|-------------------------------------------|
| `openai`         | `agent.py`, `app.py` | LLM API client                            |
| `python-dotenv`  | `agent.py`           | Loads variables from `.env`               |
| `pypdf`          | `agent.py`           | Extract text from PDF files               |
| `python-docx`    | `agent.py`           | Extract text from DOCX files              |
| `python-pptx`    | `agent.py`           | Extract text from PPTX files              |
| `pywebview`      | `desktop.py`         | Native desktop window                     |
| `streamlit`      | `desktop.py`, `app.py` | Web UI + local server                   |
| `pyinstaller`    | build only           | Package the app into a `.exe`             |

---

## 3. Configure environment variables

Create a file named `.env` in the project root:

```ini
API_KEY=your_api_key_here
BASE_URL=https://your-endpoint/v1
MODEL=your_model_name
```

> `BASE_URL` usually needs the `/v1` suffix. Adjust to match your provider.

---

## 4. Run the terminal version

```powershell
.venv\Scripts\python agent.py
```

Type your question at the prompt. Use `quit`, `exit`, or `q` to stop.

> Before running, make sure any file path you reference (for example
> `docs/SWE202 Tutorial Topic 9.pdf`) actually exists, and consider removing
> the demo `print(run_agent(...))` line at the bottom of `agent.py`.

---

## 5. Run the desktop version

```powershell
.venv\Scripts\python desktop.py
```

`desktop.py` launches Streamlit in the background and then opens a native
window pointing at `http://localhost:8501`.

**Requirement:** an `app.py` file must exist in the project root, because
`desktop.py` runs:

```
streamlit run app.py --server.headless=true
```

If `app.py` is missing, the window will open but stay blank. A minimal
`app.py` example:

```python
import streamlit as st
from agent import run_agent

st.set_page_config(page_title="Private Review Assistant")
st.title("Private Review Assistant")

if "msgs" not in st.session_state:
    st.session_state.msgs = [
        {
            "role": "system",
            "content": (
                "You are a professional review assistant. You can read "
                "local course files. When the user asks for a review, "
                "first call read_local_file to read the content, then "
                "summarize the key points and ask whether to start a quiz. "
                "Never fabricate course content."
            ),
        }
    ]

if "history" not in st.session_state:
    st.session_state.history = []

for role, content in st.session_state.history:
    with st.chat_message(role):
        st.markdown(content)

user_input = st.chat_input("Ask something, e.g. read docs/lecture1.pdf")
if user_input:
    st.session_state.history.append(("user", user_input))
    with st.chat_message("user"):
        st.markdown(user_input)

    with st.chat_message("assistant"):
        with st.spinner("Thinking..."):
            answer = run_agent(user_input, st.session_state.msgs)
        st.markdown(answer)
    st.session_state.history.append(("assistant", answer))
```

> If the window appears empty, increase `time.sleep(2)` in `desktop.py`
> to `time.sleep(4)` or `5` to give Streamlit more time to boot.

---

## Project layout

```
project_root/
├── .venv/                 # virtual environment (generated)
├── .env                   # API configuration (create manually)
├── agent.py               # CLI version
├── desktop.py             # desktop wrapper
├── app.py                 # Streamlit UI (required by desktop.py)
├── requirements.txt       # dependency list
└── docs/                  # local course files (optional)
```

---

## Optional: package with PyInstaller

### Terminal version (`agent.py`)

```powershell
.venv\Scripts\pyinstaller --onefile --console ^
  --add-data ".env;." ^
  --add-data "docs;docs" ^
  --hidden-import=pypdf ^
  --hidden-import=docx ^
  --hidden-import=pptx ^
  --name ReviewAssistant ^
  agent.py
```

Output: `dist\ReviewAssistant.exe`.

### Desktop version (`desktop.py`)

`desktop.py` uses `subprocess.Popen([".venv\\Scripts\\streamlit", ...])`,
which does **not** work inside a PyInstaller bundle. Instead, create a new
entry script `run_desktop.py` that starts Streamlit in-process:

```python
import sys
import os
import threading
import time
import streamlit.web.cli as stcli
import webview


def run_streamlit():
    base_dir = sys._MEIPASS if getattr(sys, "frozen", False) else os.path.dirname(os.path.abspath(__file__))
    app_path = os.path.join(base_dir, "app.py")
    sys.argv = [
        "streamlit",
        "run",
        app_path,
        "--server.headless=true",
        "--global.developmentMode=false",
    ]
    stcli.main()


if __name__ == "__main__":
    threading.Thread(target=run_streamlit, daemon=True).start()
    time.sleep(3)
    webview.create_window(
        title="Private Review Assistant",
        url="http://localhost:8501",
        width=1000,
        height=800,
    )
    webview.start()
```

Then build:

```powershell
.venv\Scripts\pyinstaller --onefile --windowed ^
  --add-data "app.py;." ^
  --add-data ".env;." ^
  --add-data "docs;docs" ^
  --hidden-import=clr ^
  --hidden-import=pythonnet ^
  --hidden-import=clr_loader ^
  --hidden-import=streamlit.web.cli ^
  --collect-all streamlit ^
  --name ReviewAssistantDesktop ^
  run_desktop.py
```

> Tip: while debugging, use `--console` and drop `--onefile` to see
> error messages and inspect the generated folder. Switch back to
> `--windowed --onefile` only after everything works.

---

## Troubleshooting

| Symptom                                      | Cause                                              | Fix                                                        |
|----------------------------------------------|----------------------------------------------------|------------------------------------------------------------|
| `系统找不到指定的路径` on activate            | `.venv` not in the current folder                  | `cd` to the project root, or create it with `python -m venv .venv` |
| `ModuleNotFoundError`                        | Dependencies not installed                         | Re-run the `pip install` command                           |
| `No API key` / empty responses               | `.env` missing or not loaded                       | Place `.env` next to `agent.py`; verify variable names     |
| `找不到文件 ...pdf`                          | File path incorrect                                | Use paths relative to the project root                     |
| Desktop window stays blank                   | Streamlit not ready, or `app.py` missing           | Add `app.py`, increase `time.sleep(...)`                   |
| `streamlit` is not recognized as a command   | Using a system-level path                          | Always run via `.venv\Scripts\...`                         |

---

## License

For personal study use.