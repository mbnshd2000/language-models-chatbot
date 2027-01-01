# Language Models and Chatbots

A clear, runnable notebook showing how to use language models for text generation, translation, named entity recognition, and chat.

## Contents

- `language-models-chatbot.ipynb` � complete examples using the OpenAI API, T5, BERT, TinyLlama, and optional local GPT-2 inference
- `requirements.txt` � Python packages used by the notebook

## Run the notebook

Open `language-models-chatbot.ipynb` in Visual Studio Code with the Jupyter extension, JupyterLab, or Google Colab. Run the cells in order.

Install PyTorch for your operating system from the [official PyTorch instructions](https://pytorch.org/get-started/locally/), then install the other dependencies:

```bash
pip install -r requirements.txt
```

The first run downloads model files from Hugging Face. T5 and BERT need an internet connection on first use. TinyLlama downloads about 2.2 GB of weights. The optional GPT-2 section downloads about 550 MB of files. Model downloads are cached for later runs.

## OpenAI API key

Only the OpenAI text-generation section needs an API key. Set `OPENAI_API_KEY` in your environment before starting Jupyter, or add it to Google Colab Secrets and enable notebook access. The notebook does not store the key in the file. OpenAI API usage may require billing to be configured.

## Examples

1. Generate a short continuation with the OpenAI Responses API.
2. Translate an English sentence into German with T5.
3. Extract people and places with a BERT NER pipeline.
4. Keep a role-based conversation history and chat with TinyLlama.
5. Load GPT-2 from local files and generate text without an API key.

## Attribution

The completed code and explanations were prepared by the repository owner. A course starter notebook informed the examples, but its authorship and license are unknown. The original question notebook is not included. No ownership of that source material is claimed, and no license is applied to it.
