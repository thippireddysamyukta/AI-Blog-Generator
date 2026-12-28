# ✍️ AI Blog Generator

An AI-powered blog writing web application built with **Google Gemini (`gemini-2.5-flash`)** and **Gradio**. Customize your topic, target audience, tone, word count, and blog style to generate structured, Markdown-formatted blog posts in seconds.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prompt & Output Structure](#prompt--output-structure)
- [UI Controls](#ui-controls)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Notes Before Running](#notes-before-running)
- [License](#license)

---

## Overview

**AI Blog Generator** helps writers, students, and content creators draft complete blog posts from a few simple parameters. Using Gemini's text generation API inside a Gradio interface, it produces organized drafts rendered as Markdown.

## Features

- **Custom Topic & Audience:** Tailor every draft to a specific subject and reader group.
- **Multiple Tone Options:** Choose from `Proffesional`, `Casual`, `Funny`, `Sarcastic`, `Sad`, or `Technical`.
- **Adjustable Word Count:** Interactive slider ranging from **200 to 1,000 words** (default: **500**).
- **Blog Style Selection:** Radio options for **Informative**, **Storytelling**, or **SEO-Friendly**.
- **Structured Output:** Prompts Gemini to include an introduction, fun facts, tips, advantages, and a conclusion.
- **Markdown Rendering:** Displays clean, formatted blog output directly in Gradio.

## Prompt & Output Structure

Every generated blog post asks Gemini to include:

1. **Introduction**
2. **Fun Facts**
3. **Tips**
4. **Advantages**
5. **Conclusion**

## UI Controls

| Control | Widget Type | Options / Range |
| --- | --- | --- |
| Topic | `gr.Textbox` | Free text |
| Audience | `gr.Textbox` | Free text |
| Tone | `gr.Dropdown` | `Proffesional`, `Casual`, `Funny`, `Sarcastic`, `Sad`, `Technical` |
| Word Count | `gr.Slider` | `200` – `1000` (default: `500`) |
| Blog Style | `gr.Radio` | `Informative`, `Storytelling`, `SEO-Friendly` |

## Tech Stack

| Component | Technology |
| --- | --- |
| Language | Python |
| AI Model / SDK | Google Gemini API (`google-genai`, `gemini-2.5-flash`) |
| Web Interface | Gradio (`gr.Interface`, Markdown output) |

## Project Structure

```text
AI-Blog-Generator/
├── .gitignore             # Git ignore rules
├── AI-Blog-Generator.py   # Gemini blog generation logic and Gradio UI
├── LICENSE                # Repository license
└── README.md              # Project documentation
```

## Prerequisites

- Python 3.9+
- A **Google Gemini API key**

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/thippireddysamyukta/AI-Blog-Generator.git
   cd AI-Blog-Generator
   ```

2. **(Optional) Create a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install google-genai gradio
   ```

4. **Configure your Gemini API key:**
   Set your API key in `AI-Blog-Generator.py` where `client = genai.Client(api_key="")` is initialized (or preferably load it from an environment variable such as `GEMINI_API_KEY`).

## Usage

After checking the notes below, run the script using its actual filename:

```bash
python AI-Blog-Generator.py
```

1. Open the local Gradio URL printed in the terminal.
2. Enter your **Topic** and **Audience**.
3. Pick a **Tone**, **Word Count**, and **Blog Style**.
4. Submit to generate your formatted blog post.

## Notes Before Running

`AI-Blog-Generator.py` has a few small notebook-export / typo issues worth fixing locally before execution:

- Line 1 contains `!pip -q install google-genai gradio`, which is Jupyter/Colab magic syntax rather than standard Python.
- `generate_blog(topic, audience, tone, words)` accepts 4 arguments, while the Gradio interface supplies 5 inputs (including **Blog Style**).
- `client.models.generate_conten(...)` is missing the trailing `t` (`generate_content`).
- `return response,text` uses a comma instead of a dot (`response.text`).
- The last line has trailing text (`blog`) after `demo.launch()`.
- A `requirements.txt` file is not included in the repository; install `google-genai` and `gradio` directly via `pip`.

## License

See the [LICENSE](LICENSE) file for details.
