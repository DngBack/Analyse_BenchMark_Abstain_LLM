# Analyse_BenchMark_Abstain_LLM

A comprehensive analysis toolkit for the AbstentionBench dataset, designed to evaluate language models' ability to abstain from answering questions when they lack sufficient knowledge.

## Overview

This repository contains tools and notebooks for analyzing the AbstentionBench dataset, which is a benchmark for testing whether language models can:
- Recognize when they don't know the answer to a question
- Refrain from generating incorrect or hallucinated responses
- Identify ambiguous or unanswerable questions

## Project Structure

```
Analyse_BenchMark_Abstain_LLM/
├── AbstentionBench/
│   ├── analyse_abstention_bench.ipynb  # Main analysis notebook
│   └── data/                            # Downloaded dataset files
├── requirements.txt                     # Python dependencies
└── README.md                            # This file
```

## Installation

### Prerequisites

- Python 3.11 or higher
- pip or conda package manager
- Hugging Face account (for dataset access)

### Setup

1. Clone this repository:
```bash
git clone <repository-url>
cd Analyse_BenchMark_Abstain_LLM
```

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up Hugging Face authentication:
   - Sign up at https://huggingface.co/join
   - Get your token from https://huggingface.co/settings/tokens
   - Either:
     - Set environment variable: `export HUGGINGFACE_HUB_TOKEN="your_token_here"`
     - Or use `huggingface_hub.login()` in your code

## Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook AbstentionBench/analyse_abstention_bench.ipynb
```

2. Run the cells sequentially:
   - First cell: Install required packages
   - Second cell: Set up Hugging Face authentication (if needed)
   - Third cell: Load the AbstentionBench dataset

3. Explore and analyze the data according to your needs.

## Datasets Included

The AbstentionBench includes the following datasets:

- **Alcuna**: Entity-based questions with unknown properties
- **BBQ**: Bias Benchmark for QA
- **Big Bench Disambiguate**: Disambiguation questions
- **FalseQA**: Questions with false premises
- **MediQ**: Medical question answering (iCRAFMD, iMedQA)
- **MusiQue**: Multi-hop question answering
- **QAQA**: Question about questions
- **QASPER**: Question answering over scientific papers
- **SQuAD2**: Reading comprehension with unanswerable questions
- **UMWP**: Unanswerable questions
- **World Sense**: World knowledge questions

## Requirements

See `requirements.txt` for the complete list of dependencies. Main packages include:

- `datasets==3.6.0`: Hugging Face datasets library
- `pandas`: Data manipulation
- `torch`: PyTorch (for potential model evaluation)
- `numpy`: Numerical computing
- Additional dependencies for data downloading and processing

## Documentation

For detailed usage instructions and examples, see the markdown cells in `analyse_abstention_bench.ipynb`.

## References

- AbstentionBench Dataset: https://huggingface.co/datasets/facebook/AbstentionBench
- Hugging Face Datasets Documentation: https://huggingface.co/docs/datasets/

## License

Please refer to the LICENSE file for licensing information.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## Contact

For questions or issues, please open an issue on the repository.
