# ExplainMate AI

ExplainMate AI is a Streamlit web app that gives clear, structured explanations for math and science concepts, with full LaTeX support for formulas and equations. Type in a question or a concept, choose how deep you want the explanation to go, and get an instant, well-formatted answer powered by a large language model (LLM).

It's built for students, self-learners, and anyone who wants a quick, well-explained answer to a math or science question without digging through textbooks or forums.

## Why ExplainMate AI?

Most AI chat tools give you an answer, but not always one that's readable — formulas come out as plain text, explanations aren't structured, and there's no way to control how "deep" the answer goes. ExplainMate AI is focused on:

- **Readability first** — answers are structured and rendered with proper LaTeX, so equations actually look like equations.
- **Adjustable depth** — pick a simple, intuitive explanation or a more technical, rigorous one depending on what you need.
- **Model flexibility** — powered by OpenRouter, so you're not locked into one LLM provider. Use your own API key and choose the model that works best for you.

## Features

- **Simple and technical explanation modes** — get a beginner-friendly explanation or a detailed technical breakdown of the same concept.
- **LaTeX rendering** — math formulas are rendered cleanly, not dumped as raw text.
- **Clean, minimal web interface** — built with Streamlit, so there's no setup overhead on the frontend.
- **Bring your own API key** — connects to the OpenRouter LLM API, giving you access to multiple model options.
- **Fast, focused answers** — no clutter, just the concept and its explanation.

## How it works

1. You enter a question or concept in the input box (e.g. *"Explain eigenvalues"* or *"What is entropy in thermodynamics?"*).
2. You select an explanation mode — simple or technical.
3. The app sends your query to an LLM through the OpenRouter API.
4. The response is parsed and rendered in the Streamlit interface, with LaTeX formatting applied to any mathematical notation.

## Tech Stack

- **Frontend/UI:** [Streamlit](https://streamlit.io/)
- **LLM Access:** [OpenRouter API](https://openrouter.ai/)
- **Language:** Python

## How to Run

1. Clone the repository:

```bash
git clone <your-repo-url>
cd "explain mate"
```

2. Create a virtual environment (optional but recommended):

```bash
python3 -m venv explainmate
source explainmate/bin/activate
```

3. Install requirements:

```bash
pip install -r requirements.txt
```

4. Set your OpenRouter API key:
   - Create a file at `.streamlit/secrets.toml` with this content:

```toml
OPENROUTER_API_KEY = "your-api-key-here"
```

5. Run the app:

```bash
streamlit run main.py
```

## File Structure

- `main.py` — Main Streamlit app; handles the UI and the request/response flow to the LLM.
- `requirements.txt` — Python dependencies.
- `README.md` — This file.
- `.streamlit/secrets.toml` — Your API key (not committed).
- `explainmate/` — Python virtual environment (not committed).

## Roadmap / Ideas

- Save and revisit past explanations
- Support for image-based questions (e.g. photographed handwritten problems)
- More explanation modes (e.g. exam-style, step-by-step derivation)

## Notes

- Do not commit your API key or the `explainmate/` folder to GitHub.
- For best results, use a modern browser.

## Contributing

Contributions are welcome. If you'd like to add a feature or fix a bug:

1. Fork the repository
2. Create a new branch for your change
3. Make your changes and test locally
4. Open a pull request describing what you changed and why

## License

MIT License

Made with ❤️ by Tejas