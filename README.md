# RoundReady

Personal interview practice workspace for **Rohith Reddy Kankanala**.

## Run a drill now

Extract the ZIP and double-click **public/practice.html**. Pick a topic, start the two-minute timer and write your answer before opening the review hint. Switching topics preserves your answers while the page stays open. Choose **Save notes** before refreshing or closing.

The offline page contains nine questions across C++ algorithms, Java OOP and project walkthroughs. Hints are fixed examples. This mode uses no microphone, network, login or AI service.

## Run the full tutorial app locally

Open the extracted RoundReady folder in VS Code. In PowerShell with Node.js 22 and npm installed, run

```powershell
Copy-Item .env.example .env.local
npm ci
```

Fill in .env.local before starting the server.

1. Create a Firebase web app, enable email/password authentication and set up Firestore. Copy the web configuration into the NEXT_PUBLIC_FIREBASE fields. Measurement ID is optional.
2. Use the same project's Firebase Admin service account for FIREBASE_PROJECT_ID, FIREBASE_CLIENT_EMAIL and FIREBASE_PRIVATE_KEY. Keep the private key quoted with escaped newlines. Keep .env.local private.
3. Provide GOOGLE_GENERATIVE_AI_API_KEY and set GEMINI_MODEL to a model available to your account that supports structured output. The original model ID is the fallback.
4. Add the Vapi public web token and workflow ID. The workflow receives username and userid and must POST JSON with type, role, level, techstack, amount and userid to /api/vapi/generate on a server reachable by the workflow. Localhost alone is inaccessible to a hosted workflow. See TUTORIAL.md for the original instructions. Cloud configuration is separate from this archive.
5. Run `npm run dev` and open http://localhost:3000. Allow microphone access for voice sessions.

The full app retains the tutorial dependency versions and requires external service setup. Review dependencies and endpoint authorization before any public deployment.

## Project origins

Adapted from [PrepWise by JavaScript Mastery](https://github.com/adrianhajdin/ai_mock_interviews/tree/96d01db148b0c80e44ffddf138ce5d04a8eb2455) and its [video tutorial](https://youtu.be/8GK8R77Bd7g). The original guide is preserved in TUTORIAL.md. The tutorial supplies the Next.js app, authentication, interview workflow integration and feedback logic.

This edition adds RoundReady branding, the offline drill page and dashboard link, notes export, an environment template and configurable Gemini model selection. The upstream snapshot has no top-level license file. Check reuse permissions before republishing.
