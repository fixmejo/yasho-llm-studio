<div align="center">

<img width="3464" height="1652" alt="1000330124" src="https://github.com/user-attachments/assets/eefe6a34-4e51-4b84-a193-2d7a7018c138" />


<h1>Yasho LLM Studio</h1>

<p><b>Your private AI workspace.</b><br>Chat with the models already running on your own computer. No cloud. No account. No tracking.</p>

<p>
<img src="https://img.shields.io/badge/Ollama-Powered-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama">
<img src="https://img.shields.io/badge/100%25-Local%20%26%20Private-0A3CFF?style=for-the-badge" alt="Local and private">
<img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT">
</p>

<p>
<a href="#-features">Features</a> &nbsp;•&nbsp;
<a href="#-installation">Installation</a> &nbsp;•&nbsp;
<a href="#%EF%B8%8F-desktop-icon">Desktop icon</a> &nbsp;•&nbsp;
<a href="#-connect-with-us">Contact</a>
</p>


</div>

---

## ✨ Features

| | |
|---|---|
| 💬 **Streaming chat** | Live replies with Stop, Regenerate, Copy, Read aloud and a tokens/sec readout |
| 🗂️ **Chat history** | Left sidebar with search, rename, delete and per-chat Markdown export |
| 🧠 **Model manager** | Lists every installed Ollama model, downloads new ones, deletes old ones |
| 🔌 **Other LLM** | Use any model name, or point to another Ollama server on your network |
| 📎 **File upload** | Text, code and images (for vision models). Drag and drop supported |
| 🎤 **Voice input** | Speak your prompt in English, Tamil or Hindi (Chrome / Edge) |
| 🌗 **Dark & light themes** | Switch instantly, remembered between sessions |
| ⚙️ **Settings** | System prompt, temperature, Ollama URL, microphone language, export all chats |
| 🖥️ **Desktop app** | Installs with the Yasho logo as a real desktop icon |
| 📬 **Contact page** | Reach the Fixmejo team in one click |

<img width="1600" height="809" alt="1000330322" src="https://github.com/user-attachments/assets/796f547d-3399-4602-b76c-7815692fa284" />
<img width="1600" height="750" alt="1000330321" src="https://github.com/user-attachments/assets/58afdaa5-dfe2-4712-ab05-f00804405559" />
<img width="1600" height="805" alt="1000330320" src="https://github.com/user-attachments/assets/e4080616-2d4a-4709-9281-d346147f21d6" />


</div>

## 🚀 Installation

### Step 1 · Install Ollama

- **Windows / macOS:** download the installer from [ollama.com/download](https://ollama.com/download) and run it. Ollama keeps running in the background.
- **Linux:** `curl -fsSL https://ollama.com/install.sh | sh`

Check it works:

```bash
ollama --version
```

### Step 2 · Download a model

```bash
ollama pull llama3.2
```

That is about 2 GB. Other good choices: `qwen2.5:7b`, `mistral:7b`, and `llava` (understands images). You can also download models later from the **Models** page inside the app.

### Step 3 · Install Python (3.8 or newer)

- **Windows:** get it from [python.org/downloads](https://www.python.org/downloads/) and **tick "Add Python to PATH"** during setup.
- **macOS:** `brew install python3` or use the python.org installer.
- **Linux:** usually pre-installed. If not: `sudo apt install python3`

Check it works (`python3 --version` on Linux / macOS):

```bash
python --version
```

### Step 4 · Get Yasho LLM Studio

**Option A: with Git**

```bash
git clone https://github.com/fixmejo/yasho-llm-studio.git
cd yasho-llm-studio
```

**Option B: without Git**

On the GitHub page click **Code → Download ZIP**, then extract it and open the extracted folder.

### Step 5 · Start the app

| Platform | Command |
|---|---|
| **Windows** | Double-click `run.bat` |
| **Linux / macOS** | `chmod +x run.sh && ./run.sh` |
| **Any OS** | `python server.py` (use `python3` on Linux / macOS) |

Your browser opens at **http://localhost:8080**. At the bottom of the sidebar you should see a green dot with **"Ollama connected"** and your model count.

### Step 6 · Start chatting

Choose a model from the dropdown at the top, type your message and press **Enter**. Your chats appear in the left sidebar and stay saved in your browser.

Optional environment variables: `PORT=9000` · `OLLAMA_HOST=192.168.1.5:11434`

<details>
<summary><b>Run without Python</b></summary>

Open `index.html` directly in your browser, then allow it once in Ollama:

- Windows: `setx OLLAMA_ORIGINS "*"` then restart Ollama
- Linux / macOS: `OLLAMA_ORIGINS="*" ollama serve`

</details>

### Update or uninstall

- **Update:** run `git pull` (or download the new ZIP and replace the folder). Your chats are kept.
- **Uninstall:** delete the project folder and the desktop shortcut. Ollama and your models are not affected.

## 🖥️ Desktop icon

| Platform | How |
|---|---|
| **Windows** | Double-click `install-desktop-shortcut.bat` to put a Yasho LLM Studio icon on your Desktop |
| **Linux** | Run `./install-desktop-shortcut.sh` |
| **Any OS** | Open the app in Chrome or Edge while the server is running, then click **Install as desktop app** in the sidebar |

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| "Ollama not reachable" | Start Ollama (`ollama serve`), then click **Refresh** on the Models page |
| No models listed | Run `ollama pull llama3.2` or use **Download** on the Models page |
| Mic does not work | Use Chrome / Edge, open via `http://localhost:8080`, allow microphone access |
| Image upload ignored | Choose a vision model such as `llava` or `llama3.2-vision` |

## 📁 Project structure

```
yasho-llm-studio/
├── index.html                    the whole app (UI + logic)
├── server.py                     local server + Ollama proxy (no dependencies)
├── run.bat / run.sh              one-click launchers
├── install-desktop-shortcut.*    desktop icon creators
├── manifest.webmanifest, sw.js   desktop install support
├── assets/                       logo, icons, screenshots
└── LICENSE                       MIT
```

## 🤝 Connect with us

<table>
<tr>
<td align="center" width="64"><a href="https://instagram.com/yashwanthan.mj"><img src="assets/instagram.svg" width="40" alt="Instagram"></a></td>
<td><b>Follow on Instagram</b><br><a href="https://instagram.com/yashwanthan.mj">@yashwanthan.mj</a></td>
</tr>
<tr>
<td align="center"><a href="https://github.com/fixmejo"><img src="https://img.shields.io/badge/-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a></td>
<td><b>GitHub</b><br><a href="https://github.com/fixmejo">@fixmejo</a></td>
</tr>
<tr>
<td align="center"><a href="mailto:fixmejo@gmail.com"><img src="https://img.shields.io/badge/-Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a></td>
<td><b>Email</b><br><a href="mailto:fixmejo@gmail.com">fixmejo@gmail.com</a></td>
</tr>
</table>

If Yasho LLM Studio helps you, please ⭐ **star the repo** and follow on Instagram.

## 📄 License

Released under the [MIT License](LICENSE).

<div align="center">
<br>
<img src="assets/logo.png" width="36" alt=""><br>
<sub><b>Powered by Fixmejo / Softwo</b></sub>
</div>

<img width="2225" height="1080" alt="1000331884" src="https://github.com/user-attachments/assets/753fce6b-aabc-4d1d-a522-59d2f9abc7e3" />

