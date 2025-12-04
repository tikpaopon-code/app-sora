# SoraGenius - Modern AI Video Prompt Engineer

A next-generation web application designed to generate high-quality video prompts for Sora, Runway, and Pika using Google's Gemini Vision AI. Built with Next.js 15, Tailwind CSS v4, and Framer Motion.

## Features

- **AI-Powered Analysis**: Uses Gemini Vision to analyze video frames or images for context, mood, and lighting.
- **Modern 2026 Design**: Glassmorphism, animated gradients, and fluid interactions.
- **Smart Prompt Generation**: Creates detailed prompts tailored for realistic, cinematic, or animated styles.
- **Secure**: API keys are stored locally in your browser and never sent to a backend server.

## Getting Started

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Run Development Server**:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Deployment on Vercel

This project is optimized for Vercel.

1. Push this code to a GitHub repository.
2. Go to [Vercel](https://vercel.com) and click **"Add New Project"**.
3. Import your repository.
4. **Build Settings**: The default Next.js settings work automatically.
   - Framework Preset: `Next.js`
   - Build Command: `next build`
   - Output Directory: `.next`
5. Click **Deploy**.

### Environment Variables
No server-side environment variables are required as the Gemini API key is handled client-side for user privacy.

## Tech Stack

- **Framework**: Next.js 15 (App Router)
- **Styling**: Tailwind CSS v4
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **AI**: Google Gemini 1.5 Flash (via API)
