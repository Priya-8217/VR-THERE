# VR THERE — Mumbai Web Prototype

Right care. Ready before you arrive.

This is the current hackathon website prototype. **The dedicated VR THERE mobile app will be built later.** It is not an operating ambulance or medical service.

## Run immediately

Open `index.html` from the extracted website folder in your browser. No installation, build, backend or API key is needed. For more consistent browser storage and GPS support, run `python -m http.server 8000` in that folder and visit http://localhost:8000. Phone GPS requires permission and a secure context (HTTPS or localhost). You can always choose a Mumbai pickup manually.

## GitHub upload and Pages

1. Create a repository named `VR-THERE` on GitHub.
2. Extract the supplied ZIP. Upload the files INSIDE the `VR-THERE` folder into your repository root. Do not upload the ZIP alone.
3. Ensure `index.html`, `style.css`, `app.js` and `data.js` are together at the root.
4. In repository Settings → Pages, choose Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
5. Wait for GitHub to display your published Pages URL. GitHub Pages availability depends on repository visibility and account plan.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Demo workflow

0. On the new green, white and blue home page, choose your language, try chat, or use voice input. Use the hospital coordination demo link to open the original workflow.
1. Keep Kurla as pickup, Trauma as the requirement and ICU checked.
2. Click Find suitable hospitals and explain the Readiness Card.
3. Click Request hospital on the first match.
4. Open Hospital desk. The requested hospital is selected automatically.
5. Click Accept request (demo).
6. Return to Dispatch and scroll down to Current transfer. Click Start demo journey.
7. After the 20-second animation, open Trip history to show the decision timeline.
8. For a second scenario, request a hospital again and choose Decline / capacity lost at the Hospital desk. Return to Dispatch and request a backup yourself.
9. Show Data & help, switch the guide language, and use a help topic. Read-aloud requires a compatible installed device voice.

No real hospital is contacted by these demo requests. Use only your team's test number in the optional dialler. Opening the dialler does not automatically place a call.

## Implemented

- Responsive Mumbai-only website and 140 hospital coordinate points.
- Staff-selected specialist, ICU and ventilator requirement filtering.
- Simulated resource updates and explicit hospital acceptance/decline.
- Manual backup selection after refusal or required capacity loss.
- Historical Santacruz weather date lookup, with missing values kept unknown.
- Illustrative travel-time estimates and a 20-second journey animation.
- Same-browser trip history and JSON export (no real patient records).
- English, Kannada, Hindi and Marathi homepage and rule-based chatbot replies.
- Browser speech recognition with transcript review before Send, plus read-aloud and Stop controls. Voice support varies by device; microphone permission is requested only after Speak is clicked. Browsers may process audio through their speech providers.
- Optional phone GPS with an approximate Mumbai-area boundary check.
- Optional dialler link for a user-entered team test number.

## Planned for the mobile app

Dedicated mobile app, connected multilingual AI chatbot, live road routing and traffic, live weather, validated hospital feeds, authenticated roles, multi-device request delivery, private family tracking links and robust offline synchronization. These are NOT active in this website.

## Data provenance and limits

`data.js` contains a filtered/converted copy of the two datasets supplied by the project owner:
- Hospitals In India (Anonymized).csv: exact `City == Mumbai` filter gives 140 entries; 48 Navi Mumbai entries excluded. IDs are anonymized, names and phone numbers are unavailable, and coordinates are not independently verified.
- Mumbai_1990_2022_Santacruz.csv: 11,894 daily records, 1990-01-01 through 2022-07-25; 4,681 missing precipitation values. Units were not documented in the CSV, so the UI shows raw source values without assuming units. Historical observations are not current weather or street-level flood reports.

Dataset redistribution licences have not been verified. Check the original source licences before publishing the bundled data publicly; no new dataset licence is asserted by this code package.

Availability, specialties, responses, travel speeds, ETAs and ambulance movement are simulated. ETA = straight-line distance × 1.35 / assumed speed, rounded up to minutes. The coordinate plot is not a road-navigation map. Weather is displayed as historical context and does not automatically change ETA. The selected traffic scenario controls assumed speed. Matching is rule-based; no AI model is connected.

## Tests

With Node.js installed, run `node tests/check.cjs` from this folder. It checks Mumbai data counts, missing weather values, matching requirements, acceptance, capacity loss, backup exclusion and no-match handling. Request → acceptance → journey was also checked in a browser.

## Homepage update
Green, white and blue theme with language selector, rule-based text chatbot and browser voice assistant. Hospital coordination is preserved in `demo.html`. Home chat is not stored; only the language preference is stored locally. Visit the demo for browser-local trip history.

Speech API references: https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition and https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis
