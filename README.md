<div align="center">

# InkWell

**PDF Translation System with Layout Preservation**

[![Python Version](https://img.shields.io/badge/python-3.10--3.12-blue)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-GPL--3.0-green)](LICENSE)

*A document translation tool that preserves layouts, mathematical equations, and formatting*

</div>

---

## Preview

<div align="center">

### Translation Demo

<img src="./docs/images/preview.gif" width="800" alt="Translation Preview"/>

*Watch InkWell translate a technical document while preserving its exact layout*

</div>

---

## Project Summary

InkWell is a PDF translation system built for academic and technical documents. The system translates content while maintaining the original layout structure, including mathematical notation, tables, diagrams, and cross-references. It supports multiple translation services and provides both command-line and web interfaces.

### Core Capabilities

- Layout-preserving PDF translation
- Mathematical equation and notation handling
- Multi-service translation backend (Google, DeepL, OpenAI, Azure, etc.)
- Table and diagram preservation
- Batch processing support
- Dual output: monolingual and bilingual PDFs

---

## How It Works

The system processes PDF documents through the following pipeline:

1. **Document Analysis** - Extracts text, detects layout regions using DocLayout-YOLO model
2. **Content Classification** - Identifies text blocks, equations, tables, and figures
3. **Translation** - Processes text through selected translation service while preserving special content
4. **Layout Reconstruction** - Rebuilds PDF with translated text maintaining original positioning
5. **Output Generation** - Creates both monolingual (translated only) and bilingual (side-by-side) versions

---

## Architecture

### System Components

```
┌─────────────────────────────────────────────────────────┐
│                   User Interface Layer                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Web GUI     │  │  CLI Tool    │  │  Python API  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                  Processing Layer                        │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Document Parser (PyMuPDF, Pdfminer.six)        │   │
│  └──────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Layout Detector (DocLayout-YOLO)               │   │
│  └──────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Translation Engine (Multi-service backend)     │   │
│  └──────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────┐   │
│  │  PDF Builder (Font management, layout rebuild)  │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                   Service Layer                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │  Google  │ │  DeepL   │ │  OpenAI  │ │  Azure   │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │
└─────────────────────────────────────────────────────────┘
```

### Key Technologies

- **Document Processing**: PyMuPDF, Pdfminer.six
- **Layout Detection**: DocLayout-YOLO (ONNX runtime)
- **Text Shaping**: HarfBuzz
- **Web Interface**: Gradio
- **Translation Services**: Google, DeepL, OpenAI, Azure, Gemini, Ollama, and 15+ others
- **Font Handling**: Go Noto Universal

---

## Installation and Setup

### Requirements

- Python 3.10, 3.11, or 3.12
- 4GB RAM minimum
- Internet connection for AI models and translation services

### Installation Steps

**Option 1: Install via pip**

```bash
pip install pdf2zh
```

**Option 2: Install from source**

```bash
git clone https://github.com/Byaidu/PDFMathTranslate.git
cd PDFMathTranslate
pip install -e .
```

**Option 3: Docker deployment**

```bash
docker pull byaidu/pdf2zh
docker run -d -p 7860:7860 byaidu/pdf2zh
```

---

## Usage Instructions

### Command Line Interface

**Basic usage:**
```bash
# Translate a PDF (generates both monolingual and bilingual versions)
pdf2zh document.pdf

# Specify translation service
pdf2zh document.pdf -s google

# Translate with language codes
pdf2zh document.pdf -li en -lo zh

# Translate specific pages only
pdf2zh document.pdf -p 1-5

# Process multiple PDFs
pdf2zh --dir /path/to/documents/

# Multi-threaded processing
pdf2zh document.pdf -t 4
```

### Web Interface

```bash
# Start the web interface
pdf2zh -i

# Custom port
pdf2zh -i --serverport 8080
```

Then open `http://localhost:7860` in your browser.

### Python Integration

```python
from pdf2zh import translate_pdf

# Simple translation
translate_pdf('input.pdf', 'output.pdf')

# With options
translate_pdf(
    'document.pdf',
    'translated.pdf',
    service='google',
    source_lang='en',
    target_lang='zh'
)
```

---

## Translation Services

The system supports multiple translation backends. Select based on quality requirements and availability.

**Free Options:**
- Google Translate (default)
- Bing Translator

**API-based Services (require API keys):**
- DeepL
- OpenAI (GPT-3.5/GPT-4)
- Azure Translator
- Google Gemini
- Anthropic Claude
- Ollama (local models)

**Chinese Services:**
- Tencent, Baidu, Alibaba, Niutrans, Caiyun, Volcengine, Youdao, Zhipu

### Configuration

```bash
# Set API key via environment variable
export OPENAI_API_KEY="your-key-here"

# Use specific service
pdf2zh document.pdf -s openai
```

---

## Command Reference

### Common Options

```bash
# Input/Output
pdf2zh <file.pdf>                    # Process single file
pdf2zh --dir <folder>                # Process directory
-o <output_dir>                      # Specify output location

# Language Settings
-li <code>                           # Source language (auto-detect if omitted)
-lo <code>                           # Target language (default: zh)

# Translation Service
-s <service>                         # Choose service (google, deepl, openai, etc.)
-t <threads>                         # Number of parallel threads

# Page Selection
-p <pages>                           # Pages to translate (e.g., "1-5,10,15-20")

# Interface
-i                                   # Start web interface
--serverport <port>                  # Custom port (default: 7860)

# Advanced
--ignore-cache                       # Skip translation cache
--compatible                         # Compatibility mode for older PDFs
```

### Examples

```bash
# Translate English PDF to Chinese using DeepL
pdf2zh paper.pdf -li en -lo zh -s deepl

# Process only first 10 pages
pdf2zh thesis.pdf -p 1-10

# Batch process all PDFs in a folder
pdf2zh --dir ./research_papers/

# Start web interface on custom port
pdf2zh -i --serverport 8080
```

---

## Testing the Application

### Quick Test

```bash
# 1. Install the package
pip install pdf2zh

# 2. Download a sample PDF or use your own
# Example: Download any research paper PDF

# 3. Run basic translation
pdf2zh your_document.pdf

# 4. Check output files
# - your_document-mono.pdf (translated version)
# - your_document-dual.pdf (side-by-side bilingual)
```

### Test Web Interface

```bash
# Start the server
pdf2zh -i

# Open browser and navigate to
# http://localhost:7860

# Upload a PDF and select:
# - Source language (or leave auto-detect)
# - Target language
# - Translation service
# Click translate and download results
```

### Verify Installation

```bash
# Check version
python -c "import pdf2zh; print(pdf2zh.__version__)"

# Run test translation
pdf2zh --help
```

---

## Additional Command Options

For comprehensive command-line options, refer to the table below:

| Option | Function | Example |
|--------|----------|---------|
| `files` | Local files | `pdf2zh ~/local.pdf` |
| `links` | Online files | `pdf2zh http://arxiv.org/paper.pdf` |
| `-i` | Start GUI | `pdf2zh -i` |
| `-p` | Partial translation | `pdf2zh example.pdf -p 1` |
| `-li` | Source language | `pdf2zh example.pdf -li en` |
| `-lo` | Target language | `pdf2zh example.pdf -lo zh` |
| `-s` | Translation service | `pdf2zh example.pdf -s deepl` |
| `-t` | Multi-threads | `pdf2zh example.pdf -t 4` |
| `-o` | Output directory | `pdf2zh example.pdf -o output` |
| `-f`, `-c` | Exceptions | `pdf2zh example.pdf -f "(MS.*)"` |
| `--compatible` | Compatibility mode | `pdf2zh example.pdf --compatible` |
| `--skip-subset-fonts` | Skip font subset | `pdf2zh example.pdf --skip-subset-fonts` |
| `--ignore-cache` | Ignore translate cache | `pdf2zh example.pdf --ignore-cache` |
| `--share` | Public link | `pdf2zh -i --share` |
| `--prompt` | Custom prompt | `pdf2zh --prompt prompt.txt` |
| `--onnx` | Custom ONNX model | `pdf2zh --onnx model/path` |
| `--serverport` | Custom WebUI port | `pdf2zh --serverport 7860` |
| `--dir` | Batch translate | `pdf2zh --dir /path/to/translate/` |
| `--config` | Configuration file | `pdf2zh --config config.json` |
| `--babeldoc` | Use BabelDOC backend | `pdf2zh --babeldoc -s openai example.pdf` |

</div>

