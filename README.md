Dance Team Form — Vercel Deployment

This project is a minimal Vite + React + Tailwind app prepared to collect dance team member names and phone numbers,
allow picking contacts on supported Android browsers, and compose a WhatsApp message to the coordinator.

Coordinator WhatsApp: +91 78459 02205

=== Deploy to Vercel (recommended) ===

Option A — GitHub + Vercel (recommended):
 1. Create a GitHub repository and push this project.
 2. Go to https://vercel.com and import the GitHub repository.
 3. Vercel will detect Vite; use default build settings:
    - Build command: npm run build
    - Output directory: dist
 4. Deploy and copy the production URL to share.

Option B — Vercel CLI:
 1. Install Vercel CLI: npm i -g vercel
 2. Run: vercel login
 3. From project root run: vercel
 4. Follow prompts and receive a deployment URL.

=== Local testing ===
 1. npm install
 2. npm run dev
 3. Visit the printed local URL on your mobile browser.

=== Notes ===
- Contact Picker API is available on many Android browsers. iOS Safari does not support it; users must paste numbers manually.
- This app does not store data. It composes a WhatsApp message for users to send manually to the coordinator.
- If you want automatic storage, integrate a serverless endpoint and consent mechanism.

For any help deploying, reply with 'Help deploy' and indicate whether you'd like step-by-step screenshots or CLI guidance.
