## Introduction

The ChatGPT App is a Python-based tool enabling users to interact with OpenAI's latest GPT language models through a user-friendly interface. It's designed for developers seeking to integrate these models into their projects efficiently and cost-effectively.

## Mission

To provide developers with a seamless interface for integrating OpenAI's latest GPT language models while optimizing API costs and empowering a range of text-based functionalities.

### Objectives

- **Seamless OpenAI API Integration**: The application aims to create an interface that can smoothly incorporate the latest language models from OpenAI into users' applications and projects.

- **Support Diverse Use Cases**: The application intends to cater to many different use cases, including text generation, completion, conversation modeling, and conversation history. The aim of the app extends to the exploration of **prompt engineering**, an aspect of computer science that deals with the prompt-modeling and understanding the use of natural language processing and its effect on the LLM responses.

- **Customize Model Behavior**: The system strives to give users a high level of control over the model's behavior and outputs, meeting a wide range of requirements and usage scenarios.

- **Optimize API Costs**: The aim is to help users make the most of the OpenAI API in an economical manner by cost-efficient API utilization.
     1. This extends towards context utilization. ChatGPT works best when offered the best set of context and constraints that drive it forward to provide a response. 
    2. Utilizing more context equates to higher costs, thus driving the opportunities to reduce costs whilst providing the best answers at the same time. _This is a challenging narrative to follow effectively and efficiently_. 
    3. This section stands for a basis of future improvement of the program, including pursuing research interests and finding the best practices for efficient API usage.

- **User-Friendly Interface**: Create a user-friendly interface with options to save, name, and load conversations. The goal is to enhance the user experience and make interactions with the app intuitive.

## Scope

The ChatGPT App supports any user or developer aiming to use the latest GPT language models from OpenAI in a variety of contexts. This includes, but is not limited to, developers, researchers, and businesses aiming to integrate AI-powered language understanding and production into their frameworks or project pipelines.

The application not only covers the functional aspects of interacting with the language models, but also includes more strategic elements such as cost management and fine-tuning options. It further includes a variety of usage and control options, making it adaptable to a wide range of individual user requirements.

## Getting Started

### Setup Instructions

1. **Clone the Repository**:
   `git clone https://github.com/samahesh56/gptApp.git`

2. **Install Dependencies**:
   - Activate your virtual environment with `venv`.
   - Install dependencies with `pip install -r requirements.txt`.

3. **Setup Configuration**:
   - Customize `configs.json` as needed, either through the GUI or by hardcoding.
   - Ensure `configs.json` is in your `.gitignore` as it contains sensitive information.

4. **Start the App**:
   - Run `python main.py` to launch the program.

Upon setup, any conversations will be saved locally in the `data` folder.

## Architecture

### Overview

The application follows a modular architecture with:

- `main.py`: Initializes the app and settings.
- `gui.py`: Manages the graphical interface.
- `configuration.py`: Manages all configurations.
- `conversation_logic.py`: Handles API logic and conversation management.
  
### Components

- **`main.py`**:
  - Initializes the application.
  - Sets up logging.
  - Invokes the GUI.

- **`gui.py`**:
  - Organizes components into frames.
  - Ensures a clear interface.

- **`configuration.py`**:
  - Manages the API key and other configurations.
  - Centralized management of dynamic data.

- **`conversation_logic.py`**:
  - Handles the API client instance and API calls.
  - Manages conversation state.

- **`configs.json`**:
  - Stores sensitive and dynamic configuration data.

### Architectural Rationale

- Modularity allows for better maintainability.
- Centralization makes updates easier to manage.
- Abstraction allows flexible handling of configurations.

### Communication

- `main.py` to `gui.py`: Initiates the GUI and passes ConversationLogic.
- `gui.py` to `conversation_logic.py`: Manages user interactions.
- `conversation_logic.py` to `configuration.py`: Handles configuration updates.

## Milestones

### Milestone 1 - The Left Frame

This milestone focuses on implementing the left frame in the GUI, including title frame and conversation history management.

#### Title Frame Implementation

- Develop a `title_frame` within the Left Frame.
- Display essential information like the selected model and current token limit.
- Implement a method to update all information dynamically.

#### Conversation History Management and Display

- Introduce a frame to display saved conversation files.
- Utilize a `tk.Listbox` or equivalent to show history.
- Implement file management and a scrollbar for navigation.

```

