# Chatbot Project

## Overview

This project implements a chatbot using Python and PyTorch. The chatbot is designed to understand user inputs and respond based on predefined intents.

## Features

- Natural Language Processing (NLP) for understanding user messages.
- A neural network model for intent classification.
- Ability to handle various intents and provide appropriate responses.
- Function mappings for executing specific actions based on user input.

## Requirements

- Python 3.11 or newer
- PyTorch
- NLTK
- NumPy
- [UV package manager](https://github.com/astral-sh/uv)
- Jupyter Notebook

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project directory:
   ```bash
   cd <project-directory>
   ```
3. Install dependencies using UV:
   ```bash
   uv pip install -r pyproject.toml
   ```
   Or, to install and sync all dependencies:
   ```bash
   uv pip sync
   ```
4. (Optional) If you want to use Jupyter Notebooks:
   ```bash
   uv pip install notebook
   ```

## Usage

1. Prepare your intents JSON file and place it in the `notebooks/data/` directory.
2. Run the chatbot:
   ```bash
   python main.py
   ```
3. Interact with the chatbot in the console.
4. For research and experimentation, open `notebooks/research.ipynb` in Jupyter Notebook:
   ```bash
   jupyter notebook notebooks/research.ipynb
   ```

## Training the Model

To train the model, ensure your intents are properly defined and use the notebook or scripts provided in the repository. (If a training script is added, update this section accordingly.)

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

## License

This project is licensed under the MIT License.

## Acknowledgments

- [PyTorch](https://pytorch.org/)
- [NLTK](https://www.nltk.org/)
- [NumPy](https://numpy.org/)
- [UV package manager](https://github.com/astral-sh/uv)
- Jupyter Notebook for interactive development and visualization.
