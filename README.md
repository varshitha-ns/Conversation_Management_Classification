Conversation Management & Classification using Groq API
Overview

This repository contains a Google Colab notebook that implements two core tasks using Groq API (OpenAI-compatible SDK):

Conversation Management & Summarization

JSON Schema Classification & Information Extraction

The solution demonstrates maintaining conversation history, periodic summarization, truncation options, and structured information extraction from user chats.

Task 1: Managing Conversation History with Summarization

Features implemented:

Maintain full conversation history (user + assistant messages).

Truncate conversation history by:

Number of turns (last n messages)

Character/word length

Perform periodic summarization every k-th run.

Summaries are concise, highlighting main intents, key facts, and action items.

Customizable model used: llama-3.3-70b-versatile (Groq API).

Sample Output:

Full history (turns):
user: Hi, I'd like help booking a flight from Bengaluru to London next month.
assistant: Assistant reply placeholder for message 1.
user: I prefer morning flights and a vegetarian meal.
assistant: Assistant reply placeholder for message 2.

[Periodic Summarization at k=2]:
Summary produced:
 **Summary:**
User: Varshitha (varshitha@example.com)
Travel: Bengaluru to London on Oct 12
Preferences: morning flights, vegetarian meal
Hotel request: near central London with gym facilities
Next step: provide flight options and hotel suggestions.

Task 2: JSON Schema Classification & Information Extraction

Features implemented:

Extract 5 fields from chats: name, email, phone, location, age.

Uses function calling with Groq API (OpenAI-compatible SDK).

Outputs are validated against a strict JSON schema.

Robust to:

Full sentences, structured lines, long paragraphs

Missing fields

Noisy or extra text

Sample Input & Output:

Input: Hi, I'm Rajesh Kumar. My email is raj.k@example.in and phone +91-9876543210. I'll be in Mumbai next week. Age 29.
Parsed: {'name': 'Rajesh Kumar', 'email': 'raj.k@example.in', 'phone': '+91-9876543210', 'location': 'Mumbai', 'age': '29'}
Validation: ✅ valid against schema


Edge Case Testing:

Long paragraphs

Multiple people in text

Mixed formatting of phone/email

Missing fields

Setup Instructions

Clone this repository:

git clone https://github.com/your-username/Conversation-Task-Groq.git


Open the notebook in Google Colab.

Set up the Groq API client in a code cell:

from openai import OpenAI

client = OpenAI(
    api_key="YOUR_GROQ_API_KEY",
    base_url="https://api.groq.com/openai/v1"
)


Run all cells to see outputs for both Task 1 and Task 2.

Notes

All code is pure Python + Groq API, no frameworks used.

All outputs are visible in the notebook.

API key is required for execution (replace placeholder in notebook).

Periodic summarization frequency (k) and truncation settings are customizable.

Repository Structure
Conversation-Task-Groq/
│
├─ Conversation_Management_Classification.ipynb   # Colab notebook with Task 1 & 2
├─ README.md                                      # This file
