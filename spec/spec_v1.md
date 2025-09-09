Product Specification: AI-Assisted Terminal App (Cross-Platform Mobile)
1. Overview
This document outlines the product specification for a cross-platform mobile application, "AI Terminal," built with Flutter. The app's core purpose is to provide a fully functional AI-assisted SSH client for iOS and Android. This AI will help users by generating, explaining, and troubleshooting terminal commands using natural language, significantly improving developer and sysadmin productivity on the go while connected to a remote server.
2. Target Audience
* Developers & Coders: Individuals who need to run commands, manage remote servers, or execute scripts from their mobile devices.
* System Administrators: Professionals who manage servers and need quick, AI-powered assistance for troubleshooting and maintenance tasks.
* Students & Learners: Those new to the command line who want an accessible, AI-guided environment to learn and practice connecting to remote hosts.
3. Key Features
3.1. Terminal Core Functionality
* Full-Featured SSH Client: A robust terminal emulator specifically designed for SSH connections, with a fully functional keyboard, command history, and customizable text/background colors.
* Cross-Platform Support: The app must provide a consistent experience on both iOS and Android, handling platform-specific keyboard behaviors for SSH sessions.
* SSH/Shell Integration: Securely connect to remote servers via SSH, with support for key-based authentication and password management. The app will include a secure way to store and manage multiple SSH connection profiles.
3.2. AI-Assisted Commands & Code Generation
* Natural Language to Command: While connected to a remote host, users can type a natural language request (e.g., "how do I zip a directory recursively in Linux?"), and the AI will generate the correct terminal command.
* Command Explanation: When a user types a command in the remote session, the AI can provide a detailed breakdown of its function, including flags and arguments.
* Error Troubleshooting: When a command fails in the remote session, the user can ask the AI to explain the error message and suggest a solution.
* Script Generation: The AI can generate simple scripts (e.g., a Bash script to automate a task) based on a natural language description, ready for execution on the remote server.
3.3. User Interface (UI) & User Experience (UX)
* AI-First Chat-Based Terminal: The app will prioritize the AI conversation. The main screen is a single, continuous, scrollable chat feed, which will be implemented using the flutter_chat_ui package. The terminal itself is not a separate screen, but rather a dynamic component whose output is embedded directly within the chat history.
* Unified Input: A single, multi-line input text field is permanently anchored to the bottom of the screen. Users can type natural language requests for the AI or paste commands to be executed.
* Interactive Command Insertion: When the AI suggests a command, it will appear as a distinct chat bubble with an interactive element (e.g., a button) that allows the user to copy it to the input field or execute it directly on the remote host with a single tap.
* Contextual Terminal Output: Once a command is executed, its output will be displayed as a new, non-editable chat bubble. This output will be styled with a monospaced font and a dark background to mimic a real terminal, clearly differentiating it from the AI's text responses. The flutter_chat_ui package supports custom message types, making this integration straightforward.
* Interactive Persistent Command Sessions: For commands that initiate a continuous, interactive shell session (e.g., gemini-cli, vim, or a standard shell prompt), the app will create a special, dynamic message bubble in the chat view. This "session bubble" will be anchored to the bottom of the chat view so it is always visible. It will stream the live I/O from the remote session and re-route user input from the app's main text field to it.
* Dedicated Full-Screen Terminal View: A button on a terminal output chat bubble (and on the new interactive session bubbles) will allow the user to navigate to a new screen showing the full, traditional terminal. This view will be for uninterrupted command-line work, displaying a continuous session with standard terminal behavior.
* Persistent AI Context: The AI chat feed will maintain context from both the conversational prompts and the results of previous terminal commands, enabling it to provide more relevant and helpful responses.
4. Technical Stack
* Frontend Framework: Flutter (for cross-platform development).
* Terminal & SSH Library: The app will use xterm for terminal emulation and dartssh2 for handling secure SSH and SFTP connections, as both are well-maintained, cross-platform Dart packages.
* AI Backend: The application will be built with an abstraction layer to allow for easy switching between different LLM providers.
    * AI Service Interface: An abstract AIProvider interface will define the methods for interacting with the AI, such as generateCommand(prompt), explainCommand(command), etc.
    * Concrete Implementation: The initial concrete implementation will be a CactusProvider class that utilizes the cactus Flutter package for local, on-device AI inference. This is a local-first approach that ensures privacy, performance, and offline functionality.
    * Future-Proofing: This architecture allows for a GeminiProvider, OpenAIProvider, or other implementations to be created later, switching the backend with minimal changes to the rest of the application.
* AI Model: The prototype will use the Qwen/Qwen2.5-Coder-7B-Instruct-GGUF model. This model is a strong choice for this use case because it is specifically fine-tuned for code generation and understanding. Its availability in the GGUF format is compatible with the cactus framework, and different quantization levels can be chosen to balance model size and performance on mobile devices.
* Authentication & Data Storage: As a pure local utility app, the application will not rely on a backend for user authentication or data storage. Instead, all user preferences, connection profiles, and other data will be stored securely on the device itself using a combination of local storage solutions:
    * User Preferences: Non-sensitive data like app theme, font size, and layout settings will be stored using shared_preferences.
    * Structured Data: Connection profiles, including hostnames, usernames, and ports, will be stored in a structured database using the sqflite package.
    * Sensitive Data: Passwords and SSH private keys will be stored securely using a package like flutter_secure_storage, which leverages the device's native security mechanisms (e.g., iOS Keychain, Android Keystore). This process will be protected by a biometric or device authentication check using the local_auth package to ensure the user is authorized to access these credentials.
5. Non-Functional Requirements
* Performance: The terminal must be fast and responsive, with minimal input lag over the network. AI responses should be quick, ideally streaming back to the user as they are generated. The cactus local-first approach will help minimize latency.
* Security: All SSH connections must be encrypted. SSH keys and passwords will be stored in a secure, encrypted manner using flutter_secure_storage. This is a critical component for building a secure, local-first utility.
* Scalability: The app's scalability is primarily limited by the user's device. As an offline-first app, it will not face the traditional backend scalability challenges of a centralized service.
* Offline Functionality: The entire app will work offline once the AI model has been downloaded. Connection profiles and command history will be available at all times.
6. Future Features & Monetization
* Command Recognition from Photo: The input field will have an option to open the device's camera. The user can take a photo of a command line from a screen or book. The app will then use on-device OCR (Optical Character Recognition) to extract the text and present it as a suggested command in the chat.
* Code Review/Refactoring: AI can analyze user's code files on the remote server and suggest improvements.
* AI-Powered Code Snippet Management: Users can save and categorize AI-generated scripts for easy reuse.
* Subscription Model: A freemium model where the core SSH client is free, but advanced AI features (higher usage limits, advanced models, custom settings) are available via a premium subscription.
