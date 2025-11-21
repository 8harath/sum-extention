# Web Content Assistant

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-blue.svg)](https://developer.chrome.com/docs/extensions/)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-green.svg)](https://developer.chrome.com/docs/extensions/mv3/intro/)

A sophisticated browser extension that leverages Google's Gemini AI to transform how you interact with web content. Web Content Assistant intelligently extracts, summarizes, and enables deep exploration of any webpage through natural language queries, providing contextual answers with precise source attribution.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Installation](#installation)
- [Usage Guide](#usage-guide)
- [Configuration](#configuration)
- [Technical Implementation](#technical-implementation)
- [Development](#development)
- [Security Considerations](#security-considerations)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Browser Compatibility](#browser-compatibility)
- [License](#license)
- [Contributing](#contributing)

---

## Overview

Web Content Assistant is a Chrome browser extension built on Manifest V3 that addresses the challenge of information overload on the modern web. By combining intelligent content extraction algorithms with Google's Gemini AI, it enables users to:

- Quickly grasp the essence of lengthy articles through AI-generated summaries
- Ask natural language questions about page content and receive accurate, sourced answers
- Explore topics deeply through AI-suggested follow-up questions
- Locate exact text snippets that support answers directly on the source page

**Use Cases:**
- Academic research and literature review
- Professional knowledge work and competitive intelligence
- Quick fact-checking and information verification
- Learning and comprehension assistance
- Content curation and analysis

---

## Key Features

### 1. **Intelligent Content Extraction**
The extension employs a multi-strategy approach to extract meaningful content:
- Prioritizes semantic HTML5 elements (`<article>`, `<main>`, `[role="main"]`)
- Filters out navigational elements, advertisements, scripts, and boilerplate content
- Cleans and normalizes text for optimal AI processing
- Handles dynamic content through content script injection

### 2. **AI-Powered Summarization**
Generate concise, coherent summaries with customizable length:
- **50 words**: Quick overview for rapid scanning
- **100 words**: Balanced summary (default)
- **200 words**: Comprehensive summary with key details

### 3. **Context-Aware Question Answering**
Ask questions in natural language and receive:
- Direct, concise answers based on page content
- Exact source text attribution (SOURCE_TEXT extraction)
- Highlighting capability to locate answers on the original page

### 4. **Dynamic Follow-Up Suggestions**
The extension generates contextually relevant follow-up questions based on:
- The current page content
- Your original query
- The AI-generated answer
This enables progressive knowledge discovery and deeper exploration.

### 5. **In-Page Text Highlighting**
- Automatically scrolls to and highlights the exact text snippet that supports an answer
- Visual emphasis with yellow highlighting and smooth scrolling
- Previous highlights are automatically cleared when new queries are made

### 6. **Adaptive Theme System**
Three theme options for comfortable viewing in any environment:
- **Light Theme**: Traditional bright interface
- **Dark Theme**: Reduced eye strain for low-light environments
- **System Theme**: Automatically matches your OS preference

### 7. **Secure API Key Management**
- API keys stored locally in Chrome's synchronized storage
- Password-masked input field
- Never transmitted to third parties
- Persists across browser sessions

---

## Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                      Browser Extension                       │
├──────────────────┬──────────────────┬──────────────────────┤
│   popup.html     │   popup.js       │   content.js         │
│   (UI Layer)     │   (Logic Layer)  │   (Injection Layer)  │
└──────┬───────────┴────────┬─────────┴──────────┬───────────┘
       │                    │                    │
       │                    │                    │
       ▼                    ▼                    ▼
   Styles.css      Chrome APIs            Web Page DOM
                   ├─ storage.sync
                   ├─ tabs
                   └─ runtime.messaging
                         │
                         ▼
                 ┌──────────────────┐
                 │   Gemini API     │
                 │  (External AI)   │
                 └──────────────────┘
```

### Component Responsibilities

#### **popup.html** (popup.html:1-84)
- User interface structure
- Settings modal
- Theme controls
- Input/output areas

#### **popup.js** (popup.js:1-334)
- Main application logic
- Event handling and user interactions
- Gemini API communication
- Storage management
- Theme management
- Message passing to content script

#### **content.js** (content.js:1-138)
- Injected into all web pages
- DOM content extraction
- Text highlighting and scrolling
- Message listener for popup communication

#### **styles.css** (styles.css:1-275)
- CSS custom properties for theming
- Responsive layout
- Dark mode support
- Component styling

---

## Installation

### Prerequisites
- Google Chrome browser (version 88 or higher recommended)
- A valid [Google Gemini API key](https://ai.google.dev/gemini-api/docs/api-key)

### Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/8harath/sum-extention.git
   cd sum-extention
   ```

2. **Prepare Extension Assets** (Optional: Create Icons)

   The extension expects icons in the `icons/` directory. Create placeholder icons if needed:
   ```bash
   mkdir -p icons
   # Add icon16.png, icon48.png, and icon128.png to the icons/ folder
   ```

3. **Load Extension in Chrome**
   - Navigate to `chrome://extensions/`
   - Enable **Developer mode** (toggle in top-right corner)
   - Click **Load unpacked**
   - Select the `sum-extention` directory
   - The extension icon should appear in your browser toolbar

4. **Configure API Key**
   - Click the extension icon
   - Click the settings (gear) icon
   - Enter your Gemini API key
   - Click **Save**

---

## Usage Guide

### Basic Workflow

1. **Navigate** to any webpage you want to analyze
2. **Click** the Web Content Assistant icon in your browser toolbar
3. **Wait** for content extraction (status shows "Ready" when complete)

### Generating Summaries

1. Select desired summary length (50, 100, or 200 words)
2. Click **Generate Summary**
3. Wait for AI processing
4. Review summary in the result area

### Asking Questions

1. Type your question in the input field
2. Click **Ask** or press **Enter**
3. Review the answer and supporting source text
4. Click **Locate on Page** to highlight the source on the webpage
5. Optionally, click suggested follow-up questions to continue exploration

### Changing Themes

**Method 1:** Quick Toggle
- Click the moon/sun icon in the header to toggle between light and dark

**Method 2:** Settings Menu
- Open settings (gear icon)
- Select Light, Dark, or System theme
- Theme preference is saved automatically

---

## Configuration

### API Key Setup

The extension requires a Google Gemini API key for AI functionality:

1. **Obtain an API key:**
   - Visit [Google AI Studio](https://ai.google.dev/gemini-api/docs/api-key)
   - Sign in with your Google account
   - Generate a new API key

2. **Configure in extension:**
   - Open extension settings
   - Paste your API key
   - Click Save

**Security Note:** Your API key is stored locally in Chrome's synchronized storage and is never shared with third parties. However, be aware that hardcoded keys in source code pose security risks (see [Security Considerations](#security-considerations)).

### Storage Structure

The extension uses `chrome.storage.sync` to persist:
- `geminiApiKey`: Your Gemini API key
- `theme`: Selected theme preference (`"light"`, `"dark"`, or `"system"`)

---

## Technical Implementation

### Content Extraction Algorithm

The extraction logic (content.js:16-46) follows a hierarchical strategy:

1. **Clone DOM:** Creates a deep clone to avoid modifying the live page
2. **Remove noise:** Strips `<script>`, `<style>`, hidden elements, and metadata
3. **Semantic search:** Looks for content in priority order:
   - `<article>` elements
   - `[role="main"]` ARIA landmarks
   - `<main>` elements
   - `.main-content`, `#main-content` class/ID patterns
4. **Fallback extraction:** If no semantic elements found, extracts body text after removing:
   - Navigation (`<nav>`, `[role="navigation"]`)
   - Headers (`<header>`, `[role="banner"]`)
   - Footers (`<footer>`, `[role="contentinfo"]`)
   - Sidebars (`<aside>`, `.sidebar`)
5. **Text normalization:** Collapses whitespace and removes excess newlines

### API Integration

The extension communicates with Gemini API using the following endpoint (popup.js:225-260):

```
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key={API_KEY}
```

**Request Structure:**
```json
{
  "contents": [
    {
      "parts": [
        {
          "text": "prompt"
        }
      ]
    }
  ]
}
```

**Response Parsing:**
The extension extracts structured responses using regex patterns to separate:
- `ANSWER:` - The direct answer to the user's question
- `SOURCE_TEXT:` - The exact text snippet from the webpage

### Text Highlighting Mechanism

The highlighting feature (content.js:56-137) uses a DOM tree traversal algorithm:

1. Recursively searches text nodes for the target string
2. When found, splits the text node into three parts:
   - Before match
   - Match (wrapped in `<span>` with yellow background)
   - After match
3. Replaces the original text node with the three new nodes
4. Scrolls highlighted element into view with smooth behavior
5. Maintains reference to highlighted element for cleanup

### Theme System

The theme implementation uses CSS custom properties (CSS variables):
- Variables defined in `:root` for light theme
- Overridden in `[data-theme="dark"]` selector for dark theme
- System theme detects OS preference via `window.matchMedia("(prefers-color-scheme: dark)")`
- Theme changes are applied by modifying the `data-theme` attribute on `<body>`

---

## Development

### Project Structure

```
sum-extention/
├── manifest.json          # Extension manifest (Manifest V3)
├── popup.html             # Main UI
├── popup.js               # Application logic
├── content.js             # Content script for page injection
├── styles.css             # Styling
├── icons/                 # Extension icons (16x16, 48x48, 128x128)
├── components/            # React UI components (development)
│   └── ui/
├── lib/                   # Utility functions
├── hooks/                 # React hooks (development)
├── public/                # Static assets
├── package.json           # Node dependencies
├── tsconfig.json          # TypeScript configuration
├── tailwind.config.ts     # Tailwind CSS configuration
└── next.config.mjs        # Next.js configuration (development)
```

### Development Setup

1. **Install dependencies:**
   ```bash
   npm install
   # or
   pnpm install
   ```

2. **Make code changes**
   - Edit HTML, JavaScript, or CSS files as needed
   - For TypeScript components, compile with: `npm run build`

3. **Reload extension:**
   - Navigate to `chrome://extensions/`
   - Click the refresh icon on the Web Content Assistant card
   - Or use an extension reloader tool for faster iteration

### Testing

**Manual Testing Checklist:**
- [ ] Content extraction on various website types (news, blogs, documentation)
- [ ] Summary generation with different length settings
- [ ] Question answering accuracy
- [ ] Text highlighting functionality
- [ ] Theme switching (light/dark/system)
- [ ] API key persistence
- [ ] Error handling (invalid API key, network errors)

**Test Websites:**
- News articles (e.g., BBC, The Guardian)
- Technical documentation (e.g., MDN, DevDocs)
- Blog posts (e.g., Medium)
- Wikipedia articles
- Single-page applications (to test dynamic content handling)

---

## Security Considerations

### Known Security Issues

⚠️ **CRITICAL: Hardcoded API Key**

The source code contains a hardcoded Gemini API key at popup.js:321:
```javascript
const defaultApiKey = "AIzaSyAuCdW-NLtqH6gyhXYUtQ6_EAex69vgI_I"
```

**Risks:**
- Exposed API key can be extracted and abused
- Quota exhaustion from unauthorized usage
- Potential billing implications

**Recommended Actions:**
1. **Immediately revoke** the exposed API key in Google Cloud Console
2. **Remove** the hardcoded key from source code
3. **Require** users to provide their own API keys
4. **Never commit** API keys to version control
5. Consider using environment variables for development

### Best Practices Implemented

✅ **Local Storage:** API keys stored in Chrome's sync storage (not transmitted to external servers)
✅ **Password Masking:** API key input field uses `type="password"`
✅ **Content Security:** Content script only extracts text, no script execution
✅ **Minimal Permissions:** Extension requests only `activeTab` and `storage` permissions
✅ **HTTPS API Calls:** All Gemini API requests use HTTPS

---

## Limitations

### Technical Limitations

1. **Content Extraction Accuracy**
   - May struggle with heavily JavaScript-rendered content
   - Some single-page applications (SPAs) may not extract properly
   - Dynamic content loading after initial page load may be missed

2. **Content Security Policy (CSP) Restrictions**
   - Websites with strict CSP may block content script injection
   - Text highlighting may fail on such sites

3. **Text Highlighting Precision**
   - Exact text matching required - slight variations prevent highlighting
   - Multiple occurrences of the same text will highlight only the first
   - HTML entities and special characters may cause mismatches

4. **API Rate Limits**
   - Gemini API has rate limits and quotas
   - Rapid successive requests may be throttled
   - Large content may exceed token limits

### Functional Limitations

- **Language Support:** Best results with English content (Gemini API limitation)
- **Offline Mode:** Requires internet connection for AI features
- **Page Size:** Very long pages may be truncated to fit API token limits
- **Context Window:** Gemini Pro has a limited context window; extremely long pages may lose information

---

## Troubleshooting

### Common Issues and Solutions

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| "Error: Could not extract page content" | Content script failed to inject | Refresh the page and try again. Check if site has strict CSP. |
| "API request failed" | Invalid API key or network error | Verify API key is correct. Check internet connection. Ensure API key has not been revoked. |
| "No response from API" | Rate limiting or quota exceeded | Wait a few minutes and retry. Check API usage in Google Cloud Console. |
| Highlighting doesn't work | Text mismatch or CSP restriction | Ensure the source text exists verbatim on the page. Try a different website. |
| Summary is generic/inaccurate | Poor content extraction | Manually review extracted content quality. Try a different page structure. |
| Extension icon doesn't appear | Installation error | Ensure extension is enabled in chrome://extensions/. Check for console errors. |
| Theme doesn't change | JavaScript error | Check browser console for errors. Try reloading the extension. |

### Debugging

**Enable Chrome Extension Debugging:**
1. Right-click extension icon → Inspect popup
2. Check Console tab for JavaScript errors
3. Check Network tab for API request/response details

**Content Script Debugging:**
1. Open Developer Tools on the target webpage (F12)
2. Check Console for content.js errors
3. Verify content extraction: Run `extractPageContent()` in console

---

## Browser Compatibility

### Supported Browsers

| Browser | Version | Status | Notes |
|---------|---------|--------|-------|
| Google Chrome | 88+ | ✅ Fully Supported | Primary target platform |
| Microsoft Edge | 88+ | ✅ Fully Supported | Chromium-based, same APIs |
| Brave | Latest | ✅ Likely Compatible | Chromium-based |
| Opera | Latest | ⚠️ Untested | Chromium-based, should work |
| Firefox | - | ❌ Not Compatible | Requires manifest conversion to Manifest V2 |
| Safari | - | ❌ Not Compatible | Different extension API |

**Note:** The extension uses Manifest V3, which is specific to Chromium-based browsers. Porting to Firefox or Safari would require significant modifications.

---

## License

This project is licensed under the **MIT License**.

```
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

See [LICENSE](LICENSE) file for full text.

---

## Contributing

Contributions are welcome! Here's how you can help:

### Reporting Issues

When reporting bugs, please include:
- Browser version and operating system
- Steps to reproduce the issue
- Expected vs. actual behavior
- Console error messages (if any)
- Example URL where the issue occurs (if applicable)

### Submitting Pull Requests

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes with clear, descriptive commit messages
4. Test thoroughly across different websites
5. Submit a pull request with a detailed description

### Development Guidelines

- Follow existing code style and formatting
- Add comments for complex logic
- Test on multiple website types
- Ensure backward compatibility
- Update documentation for new features

---

## Acknowledgements

This project leverages several technologies and services:

- **[Google Gemini API](https://ai.google.dev/gemini-api/docs)** - Powers AI summarization and question answering
- **[Chrome Extension APIs](https://developer.chrome.com/docs/extensions/)** - Browser integration framework
- **[Next.js](https://nextjs.org/)** - Development framework (for UI component development)
- **[Tailwind CSS](https://tailwindcss.com/)** - Utility-first CSS framework
- **[Radix UI](https://www.radix-ui.com/)** - Accessible component primitives

Special thanks to the open-source community for inspiration and best practices.

---

## Project Status

**Current Version:** 1.0.0
**Status:** Active Development
**Maintained:** Yes

### Roadmap

See [Enhancements.md](./Enhancements.md) for planned features and improvements.

---

**Built with ❤️ for enhanced web browsing and learning**

For questions, issues, or feedback, please open an issue on [GitHub](https://github.com/8harath/sum-extention/issues).
