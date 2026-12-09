# Currency Converter using LangChain Tools 💱

This project demonstrates how to build a **Currency Conversion Tool using LangChain and Google Gemini**.

It uses tool calling to fetch exchange rates through the Frankfurter API and convert currency amounts based on the retrieved exchange rate.

## 🚀 Features

- **Custom LangChain Tools:** Created tools using the `@tool` decorator.
- **Exchange Rate API:** Fetches currency exchange rates using the Frankfurter API.
- **Tool Binding:** Binds multiple tools to the Gemini LLM using `bind_tools()`.
- **InjectedToolArg:** Automatically injects the conversion rate into the conversion tool.
- **Tool Execution Loop:** Uses a `while` loop to handle multiple rounds of tool calling.
- **Message History:** Maintains conversation history using LangChain messages.

## 🛠️ Technologies Used

- Python
- LangChain
- Google Gemini (`ChatGoogleGenerativeAI`)
- Frankfurter API
- Requests

## ⚙️ Tools Implemented

### 1. get_conversion_factor

Fetches the exchange rate between two currencies using the Frankfurter API.

### 2. convert

Converts a given amount using the retrieved exchange rate. The `conversion_rate` argument uses `InjectedToolArg` so the application supplies it automatically.

## 🔄 Workflow

1. User asks for currency conversion.
2. Gemini LLM requests the `get_conversion_factor` tool.
3. The application executes the API request and retrieves the exchange rate.
4. The LLM receives the tool result and requests the `convert` tool.
5. The application injects the conversion rate and executes the conversion.
6. The LLM receives the result and generates the final response.

## 📦 Installation

```bash
pip install langchain-google-genai langchain-core requests
```

Set your Google API key securely using an environment variable or notebook secrets.

## 💡 Example

**Input:**

Convert 20 USD to PKR.

**Example exchange rate:**

1 USD = 276.79 PKR

**Output:**

20 × 276.79 = 5,535.80 PKR

*Exchange rates depend on the API's returned data and date.*

## 🎯 Learning Outcomes

- Understanding LangChain custom tools.
- Learning how LLM tool binding works.
- Understanding `InjectedToolArg`.
- Implementing multi-step tool calling.
- Managing AI and tool messages in a conversation.
- Connecting external APIs with LLM applications.

---

## 👩‍💻 Author

**Javairiya Naeem**

GitHub: [JiyaSheikh06](https://github.com/JiyaSheikh06)
