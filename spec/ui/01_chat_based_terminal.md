# UI Specification: AI-First Chat-Based Terminal

- **Component:** Main Screen
- **Description:** The main screen of the application will be a single, continuous, scrollable chat feed. This feed will display the conversation between the user and the AI, as well as the output from terminal commands.
- **Implementation:**
    - Use the `flutter_chat_ui` package to build the chat interface.
    - The terminal itself is not a separate screen but a dynamic component whose output is embedded directly within the chat history.
