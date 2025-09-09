# UI Specification: Interactive Persistent Command Sessions

- **Component:** Interactive Session Bubble
- **Description:** For commands that initiate a continuous, interactive shell session (e.g., `gemini-cli`, `vim`, or a standard shell prompt), the app will create a special, dynamic message bubble in the chat view.
- **Behavior:**
    - This "session bubble" will be anchored to the bottom of the chat view so it is always visible.
    - It will stream the live I/O from the remote session.
    - It will re-route user input from the app's main text field to the interactive session.
