# OpenAI Responses API vs Chat Completions API

## 1. What are these APIs?

Both **Responses API** and **Chat Completions API** are interfaces for communicating with LLMs (Large Language Models).

Your Python application sends a request to an API, the API communicates with the model, and you receive the generated response.

They differ mainly in request structure, response structure, and supported capabilities.

## 2. Responses API

The Responses API is OpenAI's newer API interface for interacting with models.

### Example

```python
from openai import OpenAI

client = OpenAI(api_key="YOUR_API_KEY")

response = client.responses.create(
    model="gpt-4.1",
    instructions="You are a helpful assistant.",
    input="What is Python?"
)

print(response.output_text)
```

### Important fields

- `client.responses.create()` – Calls the Responses API.
- `model` – Specifies the LLM.
- `instructions` – Defines the model's overall behaviour (similar to a system prompt).
- `input` – Contains the user's input.
- `response.output_text` – Extracts the generated answer.

## 3. Chat Completions API

Chat Completions is an older but still widely used API interface.

It uses a `messages` array to represent conversations with different roles.

### Example

```python
from openai import OpenAI

client = OpenAI(api_key="YOUR_API_KEY")

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {
            "role": "system",
            "content": "You are a helpful assistant."
        },
        {
            "role": "user",
            "content": "What is Python?"
        }
    ]
)

print(response.choices[0].message.content)
```

### Important fields

- `client.chat.completions.create()` – Calls the Chat Completions API.
- `messages` – Contains conversation messages.
- `system` – Defines model behaviour.
- `user` – Contains the user's question.
- `response.choices[0].message.content` – Extracts the generated answer.

## 4. Key Differences

| Concept             | Responses API         | Chat Completions             |
| ------------------- | --------------------- | ---------------------------- |
| API method          | `responses.create()`  | `chat.completions.create()`  |
| System instructions | `instructions`        | `system` message             |
| User input          | `input`               | `messages`                   |
| Extract answer      | `output_text`         | `choices[0].message.content` |
| Input tokens        | `usage.input_tokens`  | `usage.prompt_tokens`        |
| Output tokens       | `usage.output_tokens` | `usage.completion_tokens`    |

**Note:** Both APIs support additional capabilities. Responses API provides a unified interface for features such as tool use and multi-turn interactions.

## 5. How does Groq work with the OpenAI SDK?

Groq implements OpenAI-compatible API endpoints.

This means we can use the OpenAI Python SDK to communicate with Groq without needing a separate Groq SDK for Chat Completions.

### Example

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.groq.com/openai/v1",
    api_key="GROQ_API_KEY",
    max_retries=0
)

response = client.chat.completions.create(
    model="openai/gpt-oss-20b",
    messages=[
        {"role": "user", "content": "Explain Python"}
    ]
)

print(response.choices[0].message.content)
```

### How does the communication work?

1. **OpenAI SDK:** Provides the Python client and API methods.
2. **Groq endpoint:** Accepts requests using an OpenAI-compatible API format.
3. **Groq infrastructure:** Runs inference using its hosted models.
4. **Response:** Returns the generated output to your application.

### What changes when switching providers?

You can potentially switch providers by changing:

- `base_url`
- `api_key`
- `model`

Application logic can largely remain unchanged, provided the new provider supports the API features you use.

**Important:** OpenAI compatibility does not mean every OpenAI API or feature is supported by Groq.

## 6. Important Concepts to Remember

| Component    | Meaning                                                |
| ------------ | ------------------------------------------------------ |
| SDK          | Python library used to communicate with an API         |
| API endpoint | Destination where API requests are sent                |
| API method   | Interface used to perform an operation                 |
| LLM model    | AI model that processes the input and generates output |

**Example mental model:**

- SDK = Communication tool
- Endpoint = Destination
- API method = Type of request
- Model = AI doing the actual work
