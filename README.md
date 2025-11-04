<div align="center">

# InkWell

**PDF Translation System with Layout Preservation**

[![Python Version](https://img.shields.io/badge/python-3.10--3.12-blue)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-GPL--3.0-green)](LICENSE)

*A document translation tool that preserves layouts, mathematical equations, and formatting*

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
| **Metadata Preservation** | Links, bookmarks, page numbers, regenerated outlines |
| **Export Options** | Final PDF with job status and downloadable artifacts |
| **Admin Tools** | Upload/update glossaries and style guides |

### Non-Functional Requirements

| Category | Implementation |
|----------|----------------|
| **Accuracy** | Glossary enforcement, TM reuse, optional reviewer checks |
| **Performance** | Batched MT, page-level parallelism, segment caching |
| **Scalability** | Stateless API + queue workers, horizontal scaling |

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


## Project Information

### License

GNU General Public License v3.0 - see [LICENSE](LICENSE) file.

### Built With

- **PyMuPDF** - PDF document handling
- **DocLayout-YOLO** - Layout detection model
- **Gradio** - Web interface framework
- **HarfBuzz** - Text shaping engine
- **Pdfminer.six** - PDF parsing

### Repository

This project is based on [PDFMathTranslate](https://github.com/Byaidu/PDFMathTranslate) by Byaidu.

</div>

---

## 🔧 System Requirements

### Minimum
- **OS**: macOS, Linux, Windows
- **Python**: 3.10 - 3.12
- **RAM**: 4GB
- **Disk**: 2GB (for models and fonts)

### Recommended
- **RAM**: 8GB+
- **CPU**: 4+ cores
- **GPU**: Optional (for faster processing)

---

## 📝 License

This project is licensed under the AGPL-3.0 License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

Built upon the foundation of [PDFMathTranslate](https://github.com/Byaidu/PDFMathTranslate) and powered by:

- **[BabelDOC](https://github.com/funstory-ai/BabelDOC)** - Advanced document processing
- **[PyMuPDF](https://github.com/pymupdf/PyMuPDF)** - PDF manipulation
- **[DocLayout-YOLO](https://github.com/opendatalab/DocLayout-YOLO)** - Layout detection
- **[HarfBuzz](https://harfbuzz.github.io/)** - Text shaping engine
- **[Noto Fonts](https://fonts.google.com/noto)** - Universal font coverage

---


## Project Information

### License

GNU General Public License v3.0 - see [LICENSE](LICENSE) file.

### Built With

- **PyMuPDF** - PDF document handling
- **DocLayout-YOLO** - Layout detection model
- **Gradio** - Web interface framework
- **HarfBuzz** - Text shaping engine
- **Pdfminer.six** - PDF parsing

### Repository

This project is based on [PDFMathTranslate](https://github.com/Byaidu/PDFMathTranslate) by Byaidu.

</div>


- [May 9, 2025] pdf2zh 2.0 Preview Version [#586](https://github.com/Byaidu/PDFMathTranslate/issues/586): The Windows ZIP file and Docker image are now available.

  > [!NOTE]
  >
  > 2.0 Moved to a new repository under the organization: [PDFMathTranslate/PDFMathTranslate-next](https://github.com/PDFMathTranslate/PDFMathTranslate-next)
  > 
  > Version 2.0 official release has been published.




<h2 id="usage">4. Technical Details</h2>

### 4.1 Advanced options

Execute the translation command in the command line to generate the translated document `example-mono.pdf` and the bilingual document `example-dual.pdf` in the current working directory. Use Google as the default translation service. More support translation services can find [HERE](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#services).

<img src="./docs/images/cmd.explained.png" width="580px"  alt="cmd"/>

In the following table, we list all advanced options for reference:

| Option                | Function                                                                                                      | Example                                        |
| --------------------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| files                 | Local files                                                                                                   | `pdf2zh ~/local.pdf`                           |
| links                 | Online files                                                                                                  | `pdf2zh http://arxiv.org/paper.pdf`            |
| `-i`                  | [Enter GUI](#gui)                                                                                             | `pdf2zh -i`                                    |
| `-p`                  | [Partial document translation](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#partial) | `pdf2zh example.pdf -p 1`                      |
| `-li`                 | [Source language](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#languages)            | `pdf2zh example.pdf -li en`                    |
| `-lo`                 | [Target language](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#languages)            | `pdf2zh example.pdf -lo zh`                    |
| `-s`                  | [Translation service](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#services)         | `pdf2zh example.pdf -s deepl`                  |
| `-t`                  | [Multi-threads](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#threads)                | `pdf2zh example.pdf -t 1`                      |
| `-o`                  | Output dir                                                                                                    | `pdf2zh example.pdf -o output`                 |
| `-f`, `-c`            | [Exceptions](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#exceptions)                | `pdf2zh example.pdf -f "(MS.*)"`               |
| `-cp`                 | Compatibility Mode                                                                                            | `pdf2zh example.pdf --compatible`              |
| `--skip-subset-fonts` | [Skip font subset](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#font-subset)         | `pdf2zh example.pdf --skip-subset-fonts`       |
| `--ignore-cache`      | [Ignore translate cache](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#cache)         | `pdf2zh example.pdf --ignore-cache`            |
| `--share`             | Public link                                                                                                   | `pdf2zh -i --share`                            |
| `--authorized`        | [Authorization](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#auth)                   | `pdf2zh -i --authorized users.txt [auth.html]` |
| `--prompt`            | [Custom Prompt](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#prompt)                 | `pdf2zh --prompt [prompt.txt]`                 |
| `--onnx`              | [Use Custom DocLayout-YOLO ONNX model]                                                                        | `pdf2zh --onnx [onnx/model/path]`              |
| `--serverport`        | [Use Custom WebUI port]                                                                                       | `pdf2zh --serverport 7860`                     |
| `--dir`               | [batch translate]                                                                                             | `pdf2zh --dir /path/to/translate/`             |
| `--config`            | [configuration file](https://github.com/Byaidu/PDFMathTranslate/blob/main/docs/ADVANCED.md#cofig)             | `pdf2zh --config /path/to/config/config.json`  |
| `--serverport`        | [custom gradio server port]                                                                                   | `pdf2zh --serverport 7860`                     |
| `--babeldoc`          | Use Experimental backend [BabelDOC](https://funstory-ai.github.io/BabelDOC/) to translate                     | `pdf2zh --babeldoc` -s openai example.pdf      |
| `--mcp`               | Enable MCP STDIO mode                                                                                         | `pdf2zh --mcp`                                 |
| `--sse`               | Enable MCP SSE mode                                                                                           | `pdf2zh --mcp --sse`                           |

For detailed explanations, please refer to our document about [Advanced Usage](./docs/ADVANCED.md) for a full list of each option.

<h3 id="downstream">4.2 Downstream Development</h3>
For downstream applications, please refer to our document about [API Details](./docs/APIS.md) for further information about:

- [Python API](./docs/APIS.md#api-python), how to use the program in other Python programs
- [HTTP API](./docs/APIS.md#api-http), how to communicate with a server with the program installed

<h3 id="downstream">4.3 Differences between two major forks</h3>

- [Byaidu/PDFMathTranslate](https://github.com/Byaidu/PDFMathTranslate): The present and the original project for stable release.

- [PDFMathTranslate/PDFMathTranslate-next](https://github.com/PDFMathTranslate/PDFMathTranslate-next): A fork with web-ui and additional features. This fork handles a large number of marginal cases, improves PDF compatibility, and optimizes cross-column and cross-page semantic consistency, dynamic scaling, and dynamic scaling consistency, among many other translation quality improvements. However, this fork is intended solely for development and does not address compatibility issues and is not designed for community-contributions.

<h2 id="information">5. Project Information</h2>
<h3 id="citation">5.1 Citation</h3>

This work has been accepted by the *Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing: System Demonstrations* (EMNLP 2025). 

- Pre-print version: [PDFMathTranslate: Scientific Document Translation Preserving Layouts](https://arxiv.org/abs/2507.03009)

  ```
  @online{ouyang2025pdfmathtranslate,
    title = {{{PDFMathTranslate}}: {{Scientific Document Translation Preserving Layouts}}},
    shorttitle = {{{PDFMathTranslate}}},
    author = {Ouyang, Rongxin and Chu, Chang and Xin, Zhikuang and Ma, Xiangyao},
    date = {2025-07-08},
    eprint = {2507.03009},
    eprinttype = {arXiv},
    eprintclass = {cs},
    doi = {10.48550/arXiv.2507.03009},
    url = {http://arxiv.org/abs/2507.03009},
    urldate = {2025-08-27},
    pubstate = {prepublished}
  }
  ```

- The citation for the EMNLP proceedings will be provided upon release.
<!-- ```
@inproceedings{zheng-etal-2024-openresearcher,
    title = "{O}pen{R}esearcher: Unleashing {AI} for Accelerated Scientific Research",
    author = "Ouyang, Rongxin  and
      Chu, Chang and
      Xin, Zhikuang and
      Ma, Xiangyao",
    editor = "TBD",
    booktitle = "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing: System Demonstrations",
    month = nov,
    year = "2025",
    address = "Miami, Florida, USA",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/TBD/",
    doi = "TBD",
    pages = "TBD",
    abstract = "Language barriers in scientific documents hinder the diffusion and development of science and technologies. However, prior efforts in translating such documents largely overlooked the information in layouts. To bridge the gap, we introduce PDFMathTranslate, the world’s first open-source software for translating scientific documents while preserving layouts. Leveraging the most recent advances in large language models and precise layout detection, we contribute to the community with key improvements in precision, flexibility, and efficiency. The work is open-sourced at https://github.com/byaidu/pdfmathtranslate with more than 222k downloads."
}
``` -->

<h3 id="acknowledgement">5.2 Acknowledgement</h3>

- [Immersive Translation](https://immersivetranslate.com) sponsors monthly Pro membership redemption codes for active contributors to this project, see details at: [CONTRIBUTOR_REWARD.md](https://github.com/funstory-ai/BabelDOC/blob/main/docs/CONTRIBUTOR_REWARD.md)

- New backend: [BabelDOC](https://github.com/funstory-ai/BabelDOC)

- Document merging: [PyMuPDF](https://github.com/pymupdf/PyMuPDF)

- Document parsing: [Pdfminer.six](https://github.com/pdfminer/pdfminer.six)

- Document extraction: [MinerU](https://github.com/opendatalab/MinerU)

- Document Preview: [Gradio PDF](https://github.com/freddyaboulton/gradio-pdf)

- Multi-threaded translation: [MathTranslate](https://github.com/SUSYUSTC/MathTranslate)

- Layout parsing: [DocLayout-YOLO](https://github.com/opendatalab/DocLayout-YOLO)

- Document standard: [PDF Explained](https://zxyle.github.io/PDF-Explained/), [PDF Cheat Sheets](https://pdfa.org/resource/pdf-cheat-sheets/)

- Multilingual Font: [Go Noto Universal](https://github.com/satbyy/go-noto-universal)

<h3 id="contrib">5.3 Contributors</h3>

<a href="https://github.com/Byaidu/PDFMathTranslate/graphs/contributors">
  <img src="https://opencollective.com/PDFMathTranslate/contributors.svg?width=890&button=false" />
</a>

![Alt](https://repobeats.axiom.co/api/embed/dfa7583da5332a11468d686fbd29b92320a6a869.svg "Repobeats analytics image")

For details on how to contribute, please consult the [Contribution Guide](https://github.com/Byaidu/PDFMathTranslate/wiki/Contribution-Guide---%E8%B4%A1%E7%8C%AE%E6%8C%87%E5%8D%97).


<h3 id="star_hist">5.4 Star History</h3>

<a href="https://star-history.com/#Byaidu/PDFMathTranslate&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Byaidu/PDFMathTranslate&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Byaidu/PDFMathTranslate&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Byaidu/PDFMathTranslate&type=Date"/>
 </picture>
</a>
