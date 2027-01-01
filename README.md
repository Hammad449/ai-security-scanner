# AI Security Scanner

A command-line tool that uses Google's Gemini API to statically analyze a source code file for security vulnerabilities. Point it at a file and it reports each finding with a severity level, a description of the issue, its potential impact, and a suggested fix — all color-coded in the terminal for quick scanning.

## Features

- Scans any single source file for security issues (e.g. SQL injection, command injection, weak/broken hashing, hardcoded credentials, and other common vulnerability classes)
- Uses Google's Gemini API to perform the analysis
- Structured output per finding: `SEVERITY`, `TYPE`, `DESCRIPTION`, `IMPACT`, and `FIX`
- Severity levels (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`) are color-coded in the terminal via `colorama` for quick triage
- Graceful handling of API/connection errors

## Requirements

- Python 3.10+
- A Google Gemini API key ([Google AI Studio](https://aistudio.google.com/))

## Setup

1. Clone the repository:
   ```bash
   git clone "https://github.com/Hammad449/ai-security-scanner.git"
   cd ai-security-scanner
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate      # Windows
   source venv/bin/activate   # macOS/Linux
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure your API key:
   ```bash
   cp .env.example .env
   ```
   Then edit `.env` and set `GOOGLE_API_KEY` to your own Gemini API key.

## Usage

```bash
python scanner.py <path_to_file>
```

Example:

```bash
python scanner.py vulnerable.py
```

## Demo file

`vulnerable.py` is included as an intentionally vulnerable sample file for testing and demoing the scanner. It deliberately contains a handful of classic issues — SQL injection, MD5-based password hashing, OS command injection, and hardcoded credentials — so the scanner has something to detect. The credentials in that file are fake placeholders for demonstration purposes only, not real secrets.

## License

Licensed under the [MIT License](LICENSE).
