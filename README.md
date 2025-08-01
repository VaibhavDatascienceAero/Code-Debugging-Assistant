[README_Code_Debugging_Assistant.md](https://github.com/user-attachments/files/21545120/README_Code_Debugging_Assistant.md)
# 🧰 OpenAI Code Debugging Assistant

An intelligent debugging tool that helps you understand and fix Python errors quickly. Upload a script, and the agent runs, analyzes, and fixes it using OpenAI GPT.

---

## 🚀 Project Overview

This tool provides an interactive UI to upload Python code, execute it, catch exceptions, and generate human-readable explanations and fixes using GPT.

Ideal for:
- Beginners learning Python
- Developers looking for fast debugging help
- Educators creating self-debugging notebooks

---

## 🧠 How It Works

1. **Upload Script**: User uploads a `.py` file via the Gradio UI.
2. **Run & Capture**: The tool executes the script and captures any exceptions or tracebacks.
3. **Analyze**: GPT processes the error, identifies likely causes, and suggests corrections.
4. **Respond**: A corrected version of the code or a detailed explanation is returned.

---

## 🛠️ Components Used

| Component         | Purpose                                 |
|-------------------|------------------------------------------|
| 🧠 OpenAI GPT      | Analyzes traceback and suggests fixes     |
| ⚙️ Python Execution | Runs uploaded script in a sandbox         |
| 🧾 Error Parser     | Extracts and formats errors for GPT      |
| 🖼️ Gradio           | UI for code upload and output display    |
| 🧰 ComputerTool     | Tool abstraction to run local execution |

---

## 📂 Project Structure

```
.
├── Code Debugging Assistant.ipynb    # Core logic and UI
├── app.py (optional)                 # For standalone launch
├── requirements.txt                  # Python dependencies
├── .env                              # OpenAI API key (never commit)
```

---

## 🎮 How to Run the App

1. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Set your OpenAI API Key**
   Create a `.env` file with:
   ```
   OPENAI_API_KEY=your_key_here
   ```

3. **Run the App**
   ```bash
   python app.py
   ```
   Or open the notebook and run all cells.

---

## 💡 Features

- Upload Python scripts via drag & drop
- Handles runtime errors and syntax issues
- GPT gives detailed explanations and corrected code
- Clean and intuitive Gradio interface

---

## 🧪 Use Cases

- Debugging support for developers and students
- Teaching assistant for error handling
- Coding bootcamp companion

---

## 🧭 Future Enhancements

- Support for multi-file projects
- Fine-tuning for Python-specific suggestions
- Real-time inline fixes via AST rewriting

---

## 📜 License

MIT License – use, modify, share.

---

## 🙌 Credits

Built using [OpenAI](https://openai.com), [Gradio](https://gradio.app), and Python.

