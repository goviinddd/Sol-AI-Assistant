 # AI-Powered Interactive Learning Assistant for Classrooms 🎓🤖

This project is a **multimodal AI assistant** designed to enhance classroom learning. It provides **text and voice-based** support to students and educators, with the ability to understand and reference academic documents. The assistant is optimized for **offline, local execution** using lightweight AI models accelerated by **OpenVINO™**, making it ideal for schools with limited infrastructure.

## ⚙️ Quick Setup with Scripts

### 🔵 Windows

1. Download the following files:
   - `install.bat`
   - `run.bat`
2. Double-click `install.bat` to install dependencies and create a virtual environment.
3. Once setup completes, double-click `run.bat` to launch the assistant.

### 🟢 Linux / macOS

1. Download:
   - `install.sh`
   - `run.sh`
2. Open terminal and give execution permissions:
   ```bash
   chmod +x install.sh run.sh
3. Run the installer:
   ```bash
   ./install.sh

4. Launch the app:
   ```bash
   ./run.sh
---

### ✅ Outcomes

- Developed a fully **offline educational assistant** that runs efficiently on **CPU-only** systems.
- Achieved **real-time interaction** using **Whisper STT** and **Phi-3 Mini**, enabling smooth text and voice-based Q&A.
- Designed a lightweight **CustomTkinter GUI** to ensure accessibility in real classroom environments.
- Integrated **PDF-based contextual understanding**, allowing the assistant to respond accurately to curriculum-related queries.
- Provided **cross-platform setup scripts** for easy deployment on Windows, Linux, and macOS.

### ⚠️ Limitations

- Can process **only one PDF at a time**, limiting multi-source referencing.
- **Phi-3 Mini** model may show lower accuracy compared to larger language models.
- Lacks **text-to-speech (TTS)**, so responses are text-only.
- Limited **context window** when extracting from lengthy or complex documents.
- Requires around **5GB disk space** and **<3GB RAM**, which may challenge very low-spec systems.

### 🚀 Future Scope

- Integrate **text-to-speech** for full voice-based interaction.
- Add support for **multi-document comprehension**.
- Implement **student profiling** for more personalized responses.
- Explore **fine-tuning LLMs** based on academic curriculum or regional needs.
- Develop a **web-based version** to broaden accessibility.
---
## 🎥 Demo
👉 [Click here to watch the demo video](https://raw.githubusercontent.com/Farhana-git-bot/AI-Powered-Interactive-Learning-Assistant-for-Classrooms/main/demo.mp4)







