# Welcome to the SafeMinds AI Documentation!

**Project Mission:** To promote mental well-being by providing accessible, AI-powered tools for early identification and guidance regarding potential signs of depression.

## What is SafeMinds AI?

SafeMinds AI is a mental health support platform designed to help users gain insights into their mental state through a multi-faceted assessment process. It is a full-fledged Django application featuring:

*   **Face Data Capture:** Uses OpenCV libraries to capture facial images as part of the assessment process.
*   **PHQ-9 Questionnaire:** Incorporates the standard Patient Health Questionnaire-9, a clinically validated tool for screening depression symptoms.
*   **Voice Sentiment Analysis:** Records a short (20-second) voice sample, transcribes it using **Cloudflare Worker AI** (Speech-to-Text capabilities), and analyzes the sentiment of the resulting text using a **DistilBERT** model (also potentially via Cloudflare Worker AI).
*   **Journal Text Analysis:** Allows users to upload journal entries. The text is then analyzed for sentiment and potentially other linguistic markers using AI models (e.g., **DistilBERT** via **Cloudflare Worker AI**).
*   **Comprehensive Scoring:** Aggregates and normalizes results from the PHQ-9, voice analysis, and journal analysis to produce a single, indicative score out of 25. Higher scores suggest a greater likelihood of depressive symptoms.
*   **AI Chatbot:** Features a supportive, therapist-style chatbot powered by Google's **Gemini Flash** model to provide guidance and answer user queries based on their context.

## Purpose of this Wiki

This documentation serves as the central knowledge base for the SafeMinds AI project. It is intended for **developers, maintainers, and new team members** who need to understand, run, modify, or contribute to the platform.

Here you will find information covering:

*   **Project Setup:** Instructions for getting the development environment running locally, including API key configuration.
*   **Architecture:** An overview of the system's design, technology stack (Django, Cloudflare Workers, Gemini, etc.), and data flow.
*   **Core Features:** Detailed explanations of how each feature (face capture, PHQ-9, voice/text analysis, scoring, chatbot) is implemented (the "how") and the reasoning behind design choices (the "why").
*   **External Service Integrations:** Specifics on interacting with Cloudflare AI and Google Gemini.
*   **Data Management & Privacy:** How user data is handled, stored, and secured – a critical aspect of this application.
*   **Deployment:** Guidelines for deploying the application to staging or production environments.
*   **Contribution:** Standards and processes for contributing to the codebase.

## Key Links

Quick access to essential sections:

*   [[Getting Started]] - *Setup instructions*
*   [[Project Overview & Architecture]] - *High-level design*
*   [[Core Features]] - *Detailed feature explanations*
*   [[Data Management & Privacy]] - *Handling sensitive data*
*   [[Deployment]] - *How to deploy the application*, Core Features).