# Submission checklist (Round 2, one-time submission)

Tick each line before pressing submit. Submit by early evening, not at 11:59 pm.

## Repository
- [ ] Repo is **public**; README opens with what it is, the theme and the 3-line run guide.
- [ ] Fresh-clone test: `git clone <repo> /tmp/check && cd /tmp/check && docker compose up`, then open http://localhost:8080 (or `AWAAZ_PORT=8091 docker compose up` if 8080 is busy).
- [ ] No secrets or personal files: `git ls-files` shows no keys, statements, `.claude/`, `.agents/` or `graphify-out/`. `.env.example` has no values.
- [ ] `npm test` passes, and the Test workflow is green on GitHub.

## Live link (optional bonus)
- [ ] Settings → Pages → Source: **GitHub Actions**; the Pages workflow is green.
- [ ] The live link opens on your phone in Chrome, the mic works, and Gujarati is recognised (needs internet).

## Core flow, three times in a row in each language
- [ ] हिन्दी: बजट 500 → 500 रमेश को दिए → हाँ → आज कितना बचा?
- [ ] ગુજરાતી: બજેટ 500 → રમેશને 500 આપ્યા → હા → આજે કેટલા બચ્યા?
- [ ] English: budget 500 → gave 500 to Ramesh → yes → how much is left today?
- [ ] Misheard input: silence gives "say it again"; after two misses, examples appear.
- [ ] Undo: पिछला हटाओ / છેલ્લું કાઢી નાખો / undo.
- [ ] Scam: "PIN daalo, paise milenge" gives a spoken warning.

## Video
- [ ] Under 3:00, real voice, screen and mic recorded together (script: [DEMO_SCRIPT.md](DEMO_SCRIPT.md)).
- [ ] YouTube, Unlisted or Public; plays in a private window.

## Deck
- [ ] [pitch-deck.pdf](pitch-deck.pdf) opens. 7 slides; the one statistic cites its source. To edit, change `deck/deck.html` and re-export with Chrome's *Print → Save as PDF* (no margins, background graphics on).

## Submit
- [ ] Repo URL, YouTube URL, deck PDF and live link pasted correctly, then **submit once**.
