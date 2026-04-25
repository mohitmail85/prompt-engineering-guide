# Prompt Engineering Guide

A hands-on Jupyter notebook exploring prompt engineering strategies with practical examples using Llama 3.3 via Together AI and LangChain.

## Topics Covered

| # | Technique | Description |
|---|-----------|-------------|
| 1 | Clear & Specific Instructions | Crafting precise prompts for accurate responses |
| 2 | Partial Input Completion | Letting the model continue from incomplete prompts |
| 3 | Constraints | Controlling response length, format, and scope |
| 4 | Response Format | Structuring outputs (outlines, classifications, sentiment) |
| 5 | Zero/One/Few-Shot Prompting | Teaching by example within the prompt |
| 6 | Adding Context | Grounding responses with reference text |
| 7 | Prefixes | Guiding classification with labeled examples |
| 8 | Model Parameters | Temperature, top_p, top_k, max_tokens |
| 9 | Role Prompting | Assigning personas to shape tone and style |
| 10 | Chain of Thought | Step-by-step reasoning for complex problems |

## Tech Stack
- **LangChain** + **Together AI** (Llama 3.3 70B)
- **Jupyter Notebook**

## Setup

```bash
git clone https://github.com/mohitmail85/prompt-engineering-guide.git
cd prompt-engineering-guide
pip install langchain_together
```

Set your API key:
```bash
export TOGETHERAI_API_KEY=your_key_here
```

Then open the notebook:
```bash
jupyter notebook Prompt-engineering.ipynb
```
