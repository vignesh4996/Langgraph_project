# Project Title

This project demonstrates the use of `langchain_ollama` and `langgraph` to create a stateful application that interacts with a language model.

## Installation

To install the required dependencies, run:

```bash
pip install -r requirements.txt
```

## Usage

The application is defined in `app.py` and performs the following steps:

1. Initializes a language model (`llama3.2:3b`) using `langchain_ollama`.
2. Defines a state graph using `langgraph`.
3. Implements a `generate` function that takes a state containing user messages, invokes the language model, and returns the response.
4. Compiles the state graph into an application.
5. Invokes the application with an initial state and prints the language model's response.

To run the application, execute:

```bash
python app.py
```

## Features

- Integration with `langchain_ollama` for language model interactions.
- Use of `langgraph` to define and manage stateful workflows.
- Example of invoking a language model with a predefined state.

## Contributing

If you would like to contribute, please fork the repository and submit a pull request.

## License

This project is licensed under the MIT License. See the LICENSE file for details.