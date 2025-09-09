# UI Specification: Contextual Terminal Output

- **Component:** Terminal Output Bubble
- **Description:** The output of an executed command will be displayed as a new, non-editable chat bubble within the chat feed.
- **Styling:**
    - The output will be styled with a monospaced font.
    - It will have a dark background to mimic a real terminal.
    - This styling will clearly differentiate it from the AI's text responses.
- **Implementation:**
    - Use the custom message types feature of the `flutter_chat_ui` package.
