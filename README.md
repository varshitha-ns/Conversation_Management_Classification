# Conversation Management & Classification using Groq API

## Overview
This project implements a robust conversation management system with advanced summarization and information extraction capabilities using Groq's OpenAI-compatible API. The solution is built with pure Python and demonstrates best practices for handling conversational AI tasks.

## Features

### Task 1: Conversation Management with Summarization
- **Conversation History**: Maintains complete chat history between user and assistant
- **Smart Summarization**: 
  - Periodic summarization after every k-th turn
  - Concise, context-aware summaries
  - Preserves key information and action items
- **Truncation Options**:
  - Limit by number of messages
  - Limit by character/word count
- **Customizable**:
  - Adjust summarization frequency
  - Configure history retention
  - Choose different LLM models

### Task 2: Structured Information Extraction
- **Schema-based Extraction**:
  - Extracts: Name, Email, Phone, Location, Age
  - Validates against JSON Schema
  - Handles various input formats
- **Robust Parsing**:
  - Works with full sentences or structured data
  - Tolerates missing fields
  - Handles noisy input gracefully
- **Function Calling**:
  - Uses Groq's function calling API
  - Strict schema validation
  - Clear error reporting

## Sample Outputs

### Conversation Summarization

### Information Extraction

Input:  "Hi, I'm Rajesh Kumar. My email is raj.k@example.in and phone +91-9876543210. I'll be in Mumbai next week. Age 29."

Output: {
    'name': 'Rajesh Kumar',
    'email': 'raj.k@example.in',
    'phone': '+91-9876543210',
    'location': 'Mumbai',
    'age': '29'
}
Validation: ✅ valid against schema

**Getting Started:** :->
**Prerequisites**
Python 3.8+
Groq API key

**Clone the repository**
git clone https://github.com/your-username/Conversation-Task-Groq.git
cd Conversation-Task-Groq

**Set your Groq API** :->
from openai import OpenAI

client = OpenAI(
    api_key="your_groq_api_key_here",
    base_url="https://api.groq.com/openai/v1"
)
