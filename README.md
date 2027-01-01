# Language Models and Chatbots

A clear, runnable notebook showing how to use language models for text generation, translation, named entity recognition, and chat.

## Notebooks

| Notebook | Description |
| --- | --- |
| [`language-models-chatbot-todo.ipynb`](language-models-chatbot-todo.ipynb) | Starter version with TODO markers. Try the tasks here before checking the completed notebook. |
| [`language-models-chatbot.ipynb`](language-models-chatbot.ipynb) | Completed examples using the OpenAI API, T5, BERT, TinyLlama, and optional local GPT-2 inference. |

Open the TODO notebook first if you want to practice. Work through each TODO, then compare your solution with the completed notebook.

## Run the notebooks

Open a notebook in Visual Studio Code with the Jupyter extension, JupyterLab, or Google Colab. Run the cells in order.

Install PyTorch for your operating system from the [official PyTorch instructions](https://pytorch.org/get-started/locally/), then install the other dependencies:

```bash
pip install -r requirements.txt
```

The first run downloads model files from Hugging Face. T5 and BERT need an internet connection on first use. TinyLlama downloads about 2.2 GB of weights. The optional GPT-2 section downloads about 550 MB of files. Model downloads are cached for later runs.

## OpenAI API key

Only the OpenAI text-generation section needs an API key. Set `OPENAI_API_KEY` in your environment before starting Jupyter, or add it to Google Colab Secrets and enable notebook access. The notebooks do not store the key in the file. OpenAI API usage may require billing to be configured.

## Examples

1. Generate a short continuation with the OpenAI Responses API.
2. Translate an English sentence into German with T5.
3. Extract people and places with a BERT NER pipeline.
4. Keep a role-based conversation history and chat with TinyLlama.
5. Load GPT-2 from local files and generate text without an API key.

## Attribution

The completed code and explanations were prepared by the repository owner. The TODO notebook was supplied as a course starter; its authorship and license are unknown. It is included here so readers can practice the tasks. No ownership of the starter material is claimed, and no license is applied to it.

