# Zud AI - Voice Assistant

Zud AI is a next-generation voice assistant powered by Google's Gemini 2.5 Native Audio (Live API). It enables real-time, low-latency voice conversations with specialized modes for healthcare, speech therapy, and language learning.

## 🚀 Features

*   **Real-time Voice Interaction**: Talk to Zud naturally with continuous audio streaming using the Gemini Live API.
*   **Specialized Modes**:
    *   **General Chat**: Casual conversation.
    *   **Healthcare**: Medical advice and health information.
    *   **Speech Therapy**: Exercises for articulation, fluency, and hearing aid support (speaks slowly and clearly).
    *   **Learn English**: ESL training with pronunciation correction and vocabulary building.
    *   **Mental Wellness**: Mindfulness and emotional support.
*   **Multimodal Capabilities**:
    *   **Image Generation**: Ask Zud to "generate an image of..." and view/download the result.
    *   **Image Vision**: Attach images (even during a live call) and ask questions about them.
    *   **YouTube Integration**: Search for videos directly within the conversation.
    *   **Google Search**: Get up-to-date information from the web.
*   **Gallery**: Automatically saves generated images to a local gallery for later viewing.
*   **Multilingual Support**: Supports multiple Indian and international languages for UI and text responses (Voice output depends on Gemini's current capabilities).
*   **PWA Support**: Installable as a Progressive Web App on mobile and desktop.
*   **Privacy Focused**: Chat history and gallery data are stored locally in your browser (`localStorage`).

## 🛠️ Tech Stack

*   **Frontend**: React 19, TypeScript, Vite
*   **Styling**: Tailwind CSS
*   **AI Engine**: Google GenAI SDK (`@google/genai`) - Gemini 2.5 Flash Native Audio
*   **Audio Processing**: Web Audio API (ScriptProcessorNode, AudioContext)

## 📦 Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/your-username/zud-ai.git
    cd zud-ai
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Environment Setup**
    *   The application requires a Google Gemini API Key.
    *   It expects `process.env.API_KEY` to be available.
    *   **Note**: For this project structure, you typically need to configure your bundler (Vite) to expose the key, or use a `.env` file.
    *   Create a `.env` file in the root directory:
        ```
        VITE_API_KEY=your_gemini_api_key_here
        ```
    *   *Important*: Ensure you also have a YouTube Data API v3 key in `config.ts` for video search features.

4.  **Run Locally**
    ```bash
    npm run dev
    ```

## 🔑 Configuration

### API Keys
1.  **Gemini API**: Get your key from [Google AI Studio](https://aistudio.google.com/).
2.  **YouTube API**: Get your key from [Google Cloud Console](https://console.cloud.google.com/).
    *   Update `config.ts` with your YouTube API Key.

### Permissions
The app requires permissions for:
*   **Microphone**: For voice input.
*   **Camera/Files**: For attaching images.

## 📱 Mobile Layout
The application is optimized for mobile devices with:
*   Touch-friendly controls.
*   Sticky bottom bar (handling safe areas).
*   PWA manifest for "Add to Home Screen" functionality.

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License
This project is licensed under the MIT License.
