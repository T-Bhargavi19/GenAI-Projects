\# AI-Powered Customer Support Ticket Classification



\## Overview



A Prompt Engineering project that uses a locally hosted Large Language Model (LLM) to classify customer support tickets based on category, sentiment, and priority.



Built using Python, Ollama, and Llama 3.2 (3B), the project explores structured prompting, ambiguity handling, JSON-based outputs, and classification evaluation without relying on paid LLM APIs.



\## Key Features



\- \*\*Prompt Engineering:\*\* Role-based prompting, zero-shot classification, reusable prompt templates, and iterative prompt refinement.

\- \*\*Multi-field Classification:\*\* Predicts ticket category, customer sentiment, and priority.

\- \*\*Structured Output:\*\* Uses JSON-formatted LLM responses and Python-based JSON parsing.

\- \*\*Local LLM Integration:\*\* Connects Python to Llama 3.2 (3B) through the Ollama API.

\- \*\*Batch Processing:\*\* Processes multiple support tickets using a reusable classification function.



\## Tech Stack



Python | Ollama | Llama 3.2 (3B) | Pandas | Scikit-learn | Matplotlib | Jupyter Notebook



\## Dataset and Evaluation



\- \*\*Dataset:\*\* \[TriageIQ Customer Support Dataset](https://huggingface.co/datasets/coldstart88/triageiq-dataset)

\- Used a reproducible sample of 50 tickets from the test split.

\- Evaluated category, sentiment, and priority independently.

\- Calculated accuracy, precision, recall, and F1-score, including macro and weighted averages.

\- Calculated overall exact-match accuracy across all three predictions.



\*Note: The dataset contains synthetic customer support messages. Evaluation results reflect performance on the selected sample and should not be interpreted as production-level performance.\*



\## Project Structure



```text

GenAI-Projects/

└── 01-Prompt-Engineering/

&#x20;   ├── 01\_prompt\_engineering.ipynb

&#x20;   ├── README.md

&#x20;   └── requirements.txt

```



\## Setup and Execution



\*\*1. Install Ollama:\*\* https://ollama.com/



\*\*2. Download the model:\*\*



```bash

ollama pull llama3.2:3b

```



\*\*3. Install dependencies:\*\*



```bash

pip install requests pandas scikit-learn matplotlib jupyter

```



\*\*4. Run the notebook:\*\*



```bash

jupyter notebook

```



Open `01\_prompt\_engineering.ipynb` and execute the cells sequentially with Ollama running locally.



\## Future Enhancements



\- Experiment with additional open-weight LLMs.

\- Integrate RAG for knowledge-based customer support.

\- Build an interactive application using Streamlit.

