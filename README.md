# SMA-SAADBR

A hands-on AI experimentation project built in Python and Jupyter Notebook using `uv`, OpenAI models, LangChain, and multimodal capabilities.

This project demonstrates a practical workflow for testing modern LLM features such as:

- tokenization with `tiktoken`
- chat interactions with OpenAI models through LangChain
- local model experimentation with Ollama
- image generation with tool binding
- image understanding / vision analysis
- multilingual aspect-based sentiment analysis with structured JSON output

## Project Overview

The notebook `sma.ipynb` serves as the core workspace of the project. It contains a sequence of experiments that explore how to interact with language models programmatically and how to combine text, image, and structured-output tasks in one environment.

The project is useful for:

- learning how AI SDKs work in practice
- testing OpenAI and LangChain integrations
- exploring multimodal inputs and outputs
- building a base for future agentic or AI-powered applications

## Main Features

### 1. Tokenization with `tiktoken`
The notebook starts with tokenization experiments to understand:

- how prompts are split into tokens
- how token counts change depending on encoding
- how to decode tokens for inspection

This is especially useful when optimizing prompts or estimating API usage.

### 2. Chat with OpenAI via LangChain
The project uses `ChatOpenAI` to send structured conversations with:

- system messages
- user messages
- model responses

This demonstrates a clean way to build conversational AI workflows in Python.

### 3. Local LLM Testing with Ollama
The notebook also includes a local model example using `ChatOllama` with a `gemma3` model.

This allows comparison between:

- hosted OpenAI models
- locally running models

It is a good foundation for hybrid AI workflows.

### 4. Image Generation
The project binds an image generation tool to the OpenAI model and uses it to generate an image from a text prompt.

Example use case:
- generating a cat wearing glasses and coding with Python

This shows how tool-enabled AI responses can return rich multimodal outputs.

### 5. Vision / Image Analysis
The notebook loads a local image and sends it to a model for visual analysis.

In the current version, the image is analyzed using a prompt related to running performance, which demonstrates how to:

- encode images in Base64
- pass images to a multimodal model
- extract natural-language insights from a visual input

### 6. Multilingual Sentiment Analysis
The notebook includes an aspect-based sentiment analysis example using English, French, and German in the same input.

The model is instructed to detect sentiment about predefined aspects such as:

- `screen`
- `keyboard`
- `pad`

The output is returned as JSON, then parsed in Python for downstream usage.

This is a strong example of using LLMs for structured NLP tasks.

## Project Structure

```text
SMA-SAADBR/
├── .venv/               # Local virtual environment
├── .python-version      # Python version file
├── IMG_7197.PNG         # Sample image used for vision analysis
├── main.py              # Python entry file
├── pyproject.toml       # Project configuration and dependencies
├── README.md            # Project documentation
├── sma.ipynb            # Main notebook with AI experiments
└── uv.lock              # Locked dependency versions
```

## Technologies Used

- Python
- Jupyter Notebook
- uv
- OpenAI API
- LangChain
- tiktoken
- Ollama
- IPython display utilities
- JSON parsing for structured outputs

## Setup Instructions

### 1. Clone the repository
```bash
git clone <your-repository-url>
cd SMA-SAADBR
```

### 2. Create a virtual environment
```bash
uv venv
```

### 3. Activate the environment

**PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
```

If execution is blocked:
```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 4. Install dependencies
If dependencies are already defined in `pyproject.toml`:
```bash
uv sync
```

Otherwise, install what you need with commands like:
```bash
uv add openai langchain langchain-openai langchain-ollama tiktoken ipython jupyter
```

### 5. Configure environment variables
Set your OpenAI API key before running the notebook or scripts.

**PowerShell**
```powershell
$env:OPENAI_API_KEY="your_api_key_here"
```

You can also use a `.env` file for local development if preferred.

## Running the Project

### Launch the notebook
```bash
jupyter notebook
```
Then open:
- `sma.ipynb`

### Run the Python file
```bash
uv run main.py
```

## Example Learning Outcomes

By working through this project, you can learn how to:

- count and inspect tokens before calling an LLM
- structure prompts with system and human messages
- compare cloud and local language models
- generate images using model tool capabilities
- send images to multimodal models for analysis
- force structured JSON responses for NLP tasks
- parse and reuse LLM outputs programmatically

## Potential Improvements

This project can be extended with:

- prompt templates
- reusable utility functions
- `.env` loading with `python-dotenv`
- notebook-to-script refactoring
- error handling for API calls
- response validation with Pydantic
- a small Streamlit or FastAPI interface
- logging and cost tracking

## Use Cases

This repository can serve as a base for:

- AI learning labs
- prompt engineering experiments
- multimodal prototypes
- sentiment analysis demos
- LangChain practice projects
- OpenAI API integration testing

## Notes

- Make sure your OpenAI API key is available in the environment.
- If you use Ollama, ensure the local model is installed and running.
- Some notebook cells require internet access and valid API credentials.
- Image generation and multimodal features may depend on the model/version available in your environment.

## Author

**Saad EL MABROUK**

AI / Python experimentation project focused on OpenAI, LangChain, multimodal workflows, and structured outputs.