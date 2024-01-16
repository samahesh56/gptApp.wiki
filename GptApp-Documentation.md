# ChatGPT App Documentation

## Introduction

The ChatGPT App is a Python-based tool enabling users to interact with OpenAI's latest GPT language models through a user-friendly interface. It's designed for developers seeking to integrate these models into their projects efficiently and cost-effectively.

## Mission

To provide developers with a seamless interface for integrating OpenAI's latest GPT language models while optimizing API costs and empowering a range of text-based functionalities.

## Objectives

- **Seamless OpenAI API Integration**: Build a smooth interface for incorporating the newest OpenAI language models.
- **Support Diverse Use Cases**: The app caters to use cases including text generation, completions, and conversation models.
- **Customize Model Behavior**: Offer control over model's behavior to meet diverse requirements.
- **Optimize API Costs**: Assist in economical use of the OpenAI API by managing context and constraints.
- **User-Friendly Interface**: Ensure an intuitive experience with options to save, name, and manage conversations.

## Scope

This application supports developers, researchers, and businesses wishing to leverage AI language understanding within their digital products or research.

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

