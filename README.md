# AI Coding Agent

A command-line AI coding assistant powered by Google's Gemini API. This tool helps you work with codebases using natural language commands, similar to tools like Cursor or Claude Code. It can analyze, modify, and execute code to help with programming tasks and debugging.

## Features

- **Natural Language Interface**: Describe your coding task in plain English
- **File System Operations**: List files, read and modify file contents
- **Code Execution**: Run Python files and view their output
- **Interactive Debugging**: Get AI assistance with fixing code issues
- **Project Navigation**: Automatically explore and understand project structure
- **Context-Aware**: Maintains context of your project for more relevant assistance

## Prerequisites

- Python 3.8+
- [uv](https://github.com/astral-sh/uv) (Fast Python package installer and resolver)
- Gemini API key (from [Google AI Studio](https://ai.google.dev/))

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd CodingAgent
   ```

2. Install `uv` if you haven't already:
   ```bash
   # Using pip (recommended)
   pip install uv
   
   # Or using other installation methods (see https://github.com/astral-sh/uv)
   # curl -sSf https://astral.sh/uv/install.sh | sh
   ```

3. Set up the virtual environment and install dependencies:
   ```bash
   # Create and activate virtual environment
   uv venv
   .venv\Scripts\activate  # On Windows
   # or
   source .venv/bin/activate  # On Unix/Linux/MacOS
   
   # Install dependencies
   uv pip install -e .
   ```

4. Create a `.env` file in the project root and add your Gemini API key:
   ```
   GEMINI_API_KEY=your_api_key_here
   ```

## Usage

Run the AI Coding Agent with a natural language description of your task:

```bash
# Basic usage
python main.py "Your coding task here"

# For verbose output showing function calls
python main.py "Your coding task here" --verbose
```

### Examples

- Fix a bug in your code:
  ```bash
  python main.py "Fix the error in calculator.py where division isn't working correctly"
  ```

- Add a new feature:
  ```bash
  python main.py "Add a square root function to the calculator"
  ```

- Debug an issue:
  ```bash
  python main.py "The app crashes when I try to run it, can you help me debug?"
  ```

## Project Structure

- `main.py`: Main entry point that handles the AI agent and function calling
- `functions/`: Contains the agent's capabilities:
  - `get_files_info.py`: List files and directories
  - `get_file_content.py`: Read file contents
  - `write_file.py`: Create or modify files
  - `run_python_file.py`: Execute Python code
- `calculator/`: Example calculator application for demonstration
- `tests/`: Test files for the agent's functionality
- `pyproject.toml`: Project metadata and dependencies
- `.env`: Configuration file for API keys (not committed to version control)

## Important Disclaimers

### Ethical Use

This tool is intended for educational and development purposes only. Users must agree to the following terms:

1. **No Malicious Use**: This tool must not be used for any harmful, illegal, or unethical purposes.
2. **Data Privacy**: Be cautious when working with sensitive or private data. This tool may process and transmit data to external APIs.
3. **No Warranty**: This software is provided "as is" without any warranties of any kind.
