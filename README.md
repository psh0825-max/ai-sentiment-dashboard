# AI Sentiment Dashboard

**LightOn Plus Lab** — AI-powered real-time sentiment analysis tool

![Version](https://img.shields.io/badge/version-1.0-blue)
![AI](https://img.shields.io/badge/AI-Sentiment%20Analysis-green)

## Overview

A sleek, browser-based sentiment analysis dashboard that processes customer reviews, feedback, social media posts, or any text and provides:

- **Sentiment Classification**: Positive / Neutral / Negative with confidence scores
- **Emotion Breakdown**: Joy, Anger, Sadness, Fear, Surprise, Trust detection
- **Overall Score**: 0-100 sentiment ring with visual meter
- **Key Themes**: Extracted keywords and phrase frequency
- **Interactive Charts**: Doughnut chart distribution
- **CSV Export**: Download analysis results
- **Bilingual**: Works with English and Korean text

## Features

### Dual Analysis Modes
- **🤖 AI Mode**: Uses OpenAI GPT-4o-mini for high-accuracy analysis with nuanced emotion detection
- **⚡ Local Mode**: Client-side lexicon-based analysis — no API key needed, instant results

### Sample Datasets
- 📱 Product Reviews
- 🍜 Restaurant Reviews  
- 📲 App Store Reviews
- 🏢 Customer Service Feedback

### Visualizations
- Animated score ring (0-100)
- Sentiment distribution bar
- Emotion intensity bars
- Doughnut chart
- Color-coded review cards with confidence meters

## Tech Stack

- **Frontend**: Vanilla HTML/CSS/JS (zero-dependency, single file)
- **Charts**: Chart.js 4.x
- **AI**: OpenAI GPT-4o-mini API (optional)
- **Local NLP**: Custom sentiment lexicon with negation detection
- **Design**: Dark theme, glassmorphism, responsive

## Usage

1. Open `index.html` in any browser
2. Choose analysis mode (AI or Local)
3. Paste text or load sample data
4. Click "Analyze Sentiment" (or Ctrl+Enter)
5. Explore results across all dashboard panels
6. Export to CSV if needed

## API Key (AI Mode only)

For AI mode, enter your OpenAI API key when prompted. It's stored in `localStorage` only — never sent anywhere except OpenAI's API.

## Use Cases

- **Product teams**: Analyze user reviews and feature requests
- **Marketing**: Monitor brand sentiment across channels
- **Customer support**: Triage feedback by sentiment urgency
- **Research**: Batch analyze survey responses
- **Content creators**: Gauge audience reaction

## License

© 2026 LightOn Plus Lab. All rights reserved.
