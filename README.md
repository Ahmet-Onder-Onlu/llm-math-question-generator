# Multimodal Math Question Generator

A graduation project that generates Turkish mathematics questions with text and images. It combines RAPTOR-based retrieval, a fine-tuned Gemma 3 12B model, image generation and model-based evaluation in a single configurable pipeline.

Developed at Marmara University, Department of Computer Engineering, by Safa Kılıçkaya, Ahmet Önder Önlü and Burak Akça, supervised by Dr. Abdulsamet Aktaş (2026).

- [Final report (PDF, Turkish)](bitirme_projesi_final_raporu-1.pdf)
- [Detailed usage guide (Turkish)](docs/README.tr.md)

## Pipeline

```mermaid
flowchart LR
    A[Course documents] --> B[RAPTOR + FAISS retrieval]
    B --> C[Question generator]
    C --> D[LLM judge]
    D --> E[Question corrector]
    E --> F[Image generation]
    F --> G[VLM judge]
    G --> H[HTML, JSON and CSV output]
```

| Step | Options |
|---|---|
| Question generation | Local Gemma 3 12B with a LoRA adapter, or a model on OpenRouter |
| LLM judge | Gemini or OpenRouter |
| Question correction | Gemini or OpenRouter |
| Image generation | OpenRouter image model, local Diffusers model, or generated Matplotlib/SVG code |
| Image evaluation | Gemini or OpenRouter vision model |

The generator was fine-tuned with 4-bit QLoRA on 2,700 synthetic ninth-grade mathematics questions. The judge scores mathematical correctness, format, curriculum alignment, difficulty, visual requirements, solution quality and language clarity.

## Getting started

A CUDA-capable GPU is needed for the local model. The base model and LoRA adapter are not included in this repository.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

export GEMINI_API_KEY="..."
export OPENROUTER_API_KEY="..."
```

Set the model paths in `config.yaml`, then build the index and start the interface:

```bash
python build_rag_md.py --config config.yaml
streamlit run app.py -- --config config.yaml
```

Or run the pipeline once from the command line:

```bash
python run_chain_once.py --config config.yaml --question-count 5 --visual-question-count 2 --generate-visual
```

## Output

Each run creates a timestamped folder under `experiments/` with the full record (`experiment.json`), timings and scores (`summary.csv`), a question table (`questions.csv`), a printable question sheet (`question_page.html`) and the generated images. Sample runs are included.

## Project structure

```
app.py               Streamlit interface
build_rag_md.py      builds the RAPTOR and FAISS index
run_chain_once.py    command-line pipeline
config.yaml          models, paths, prompts and evaluation weights
src/                 retrieval, generation, judging, correction and image modules
data/md/             source documents for retrieval
experiments/         recorded runs
```

## Security note

The `openrouter_code` image option executes Python code written by a model. Use it only in an isolated environment.
