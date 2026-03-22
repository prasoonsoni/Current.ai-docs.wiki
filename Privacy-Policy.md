# Privacy Policy for Current.ai

**Last Updated: March 22, 2026**

Current.ai ("we," "us," or "our") is committed to protecting your privacy. This Privacy Policy explains how our Chrome extension handles your data.

## 1. Overview
Current.ai is a "bring-your-own-key" (BYOK) extension. We do not operate any centralized servers, and we do not collect, store, or sell your personal data on our own infrastructure. All processing happens locally on your machine or through your direct connection to the Google Gemini API.

## 2. Data Collection and Usage
Current.ai interacts with the following types of data:

### a. Webpage Content
To provide AI-powered insights, Current.ai reads the content of the webpages you visit while the extension is active. This includes text, titles, URLs, and in some cases, video transcripts (e.g., YouTube). This data is sent directly to the Google Gemini API for processing and is not stored by us.

### b. User Input and Chat History
Any messages you type into the chat widget, along with the AI's responses, are stored in your browser's local session memory. This history is cleared when you close the tab or manually use the "Clear Chat" feature. We do not have access to your conversations.

### c. Screenshots and Images
If you use the "Vision" or "Capture" features, the extension captures a snippet of your active tab. This image data is sent to the Gemini API for analysis. These images are not saved permanently by the extension and are discarded after the session ends.

### d. API Keys
Your Google Gemini API key is stored securely in your browser's local storage (`chrome.storage.local`). It is used only to authenticate your requests to Google's servers. We never see or collect your API key.

## 3. Third-Party Services
Current.ai uses the **Google Gemini API** (Generative Language API) to provide its AI features. By using this extension, you are sending data to Google. We recommend reviewing the [Google Privacy Policy](https://policies.google.com/privacy) and [Google AI Studio Terms of Service](https://aistudio.google.com/terms) to understand how they handle your data.

## 4. Data Storage
All data handled by Current.ai is stored locally in your browser using:
- `chrome.storage.local`: For persistent settings (API keys, themes, personas).
- Session memory: For active chat history in a specific tab.

## 5. Security
Because all data stays within your browser environment or travels directly to Google via an encrypted (HTTPS) connection, the risk of data interception is minimized. We follow industry best practices for Chrome extension development, including adherence to Manifest V3 security standards.

## 6. Permissions
Current.ai requests the following permissions:
- `activeTab`: To read the content of the page you are currently interacting with.
- `storage`: To save your settings and API key locally.
- `scripting`: To inject the chat UI into webpages.
- `tabs`: To manage session state across browser tabs.

## 7. Your Choices
- **API Key**: You can remove or update your API key at any time in the Settings menu.
- **Clear Data**: You can clear your chat history at any time using the "Clear Chat" button.
- **Uninstall**: Uninstalling the extension will remove all locally stored settings and data.

## 8. Changes to This Policy
We may update this Privacy Policy from time to time. Any changes will be reflected in this document with a new "Last Updated" date.

## 9. Contact Us
If you have any questions about this Privacy Policy, please contact the developer at [prasoonsoni.work@gmail.com] or open an issue on our [GitHub repository](https://github.com/prasoonsoni/Current.ai).
