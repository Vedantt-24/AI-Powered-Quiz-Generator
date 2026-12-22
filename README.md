# AI_powered quiz generator built using Python, LangChain SequentialChain and Google Gemini

## Project Overview

An AI-powered quiz generator developed using Python, LangChain, and Google Gemini.

The application automatically generates begineer-level
quiz questions and detailed explanations bases on 
user-provided topics.

## Technologies Used

- Python
- LangChain
- Google Gemini API
- Google Colab
- PromptTemplate
- LLMChain
- SequentialChain

## How it Works

1. The user enters a topic.
2. The question-generation chain creates a question.
3. SequentialChain passes the question to the answer chain.
4. The answer-generation chain produces an explanation.
5. The application displays the question and answer.

## Installation

Install the required dependencies:

```python
%pip install -q -U langchain langchain-community langchain-google-genai langchain-classic
```

## API Configuration

1. Obtain a Gemini API key from Google AI Studio.
2. Open the notebook in Google Colab.
3. Store the API key in Colab Secrets as `GEMINI_API_KEY`.
4. Enable notebook access to the secret.
5. Run the notebook cells in order.

Never hardcode API keys in notebook.

## Example

**Input Topic:** Python Programming

**Generated Questions:**

What is the purpose of the print() function in Python?

**Generated Answer:**

The print() function displays information on the console.

Example: 

```python 
print("Hello, World!")
```

## Learning Outcomes

The project demonstrates:

This project demonstrates:

- Prompt engineering
- LLM integration
- Chain composition
- Sequential workflow execution
- Automated educational content generation

## Author 

Vedant Dhadke.
