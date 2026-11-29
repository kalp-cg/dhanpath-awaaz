# DhanPath Awaaz

Speak your spending in Hindi, Gujarati or English, and hear your budget back.

Theme: **Everyday access for all** (India Runs on Voice, Round 2).

Many people who now pay by UPI cannot comfortably read a banking screen, and they depend on family to tell them what they spent. Awaaz has one screen and one big microphone. You say what you spent, it reads it back, and it saves only after you say yes. Then you ask "aaj kitna bacha?" and it answers out loud.

**Live demo:** <https://kalp-cg.github.io/dhanpath-awaaz/> · **Demo video:** <https://youtube.com/shorts/DMbmN2cU_HQ> · **Full app:** <https://github.com/kalp-cg/DhanPath> (open in Chrome or Edge, allow the microphone; works on Android phones too).

## Run it

```
docker compose up
```

Open <http://localhost:8080> in **Chrome or Edge** and allow the microphone.
If port 8080 is busy, run `AWAAZ_PORT=8091 docker compose up` and open port 8091.

No API keys, no build step, no database. `.env.example` is empty on purpose.

Without Docker, run `npm start` (needs Python 3) and open <http://localhost:8080>.

## For reviewers

- `docker compose up`, then open <http://localhost:8080>. The main screen (language picker) loads with no keys and no `.env` file.
- All code here was written during the hackathon: the language, number and intent logic in `public/js/awaaz.js`, the browser app in `public/js/app.js`, and the tests in `tests/`.
- No microphone? Tap the example sentences on screen, or the keyboard icon, to try the whole flow.

## What you can say

| Intent | हिन्दी | ગુજરાતી | English / Hinglish |
|---|---|---|---|
| Log a spend | 500 रमेश को दिए | રમેશને ૫૦૦ આપ્યા | gave 500 to Ramesh · chai 20 |
| Several at once | चाय 20 और 100 पेट्रोल | ચા 20 અને 100 પેટ્રોલ | chai 20 aur 100 petrol |
| Money received | रमेश ने 2000 दिए · मुझे 500 मिले | દોસ્તે મને 200 આપ્યા | client gave me 1000 |
| Ask what is left | आज कितना बचा? | આજે કેટલા બચ્યા? | aaj kitna bacha · how much left today |
| Ask by category | इस हफ्ते खाने पर कितना गया? | આ અઠવાડિયે પેટ્રોલ માં કેટલા ગયા? | how much on food this week |
| Set daily budget | बजट 500 | બજેટ 500 | budget 500 |
| Confirm | हाँ, सही है | હા, સાચું છે | haan · yes · sahi hai |
| Cancel | नहीं | ના | nahi · no |
| Hear today's entries | आज का हिसाब | આજનો હિસાબ | aaj ka hisaab · today's hisaab |
| Money with one person | रमेश का हिसाब | રમેશનો હિસાબ | Ramesh ka hisaab |
| Undo the last save | पिछला हटाओ | છેલ્લું કાઢી નાખો | pichla hatao · undo |
| What can I say? | मदद | મદદ | madad · help |

On first use Awaaz asks for a daily budget ("बजट 500"), then for spending. Example sentences are shown from the start and can be tapped, so the flow can be tried without a microphone.

Amounts are understood as digits (500), native digits (५००, ૫૦૦) or words (पाँच सौ, પાંચસો, paanch sau, डेढ़ हजार).

**Misheard input.** An empty result, or a low-confidence one (below 0.6) with nothing usable, gets a spoken "माफ़ कीजिए, फिर से बोलिए". What the browser heard is always shown on screen. After two misses, three example sentences appear and can be tapped. Nothing is saved without a read-back and a yes.

**Scam warning.** If you describe a common UPI fraud script, Awaaz warns you out loud and gives the national cyber-fraud helpline 1930. Examples: "PIN daalo, paise milenge", an OTP request, a KYC link, a lottery prize, a collect request, a screen-sharing app. This is a helper, not a guarantee. It reacts only to what you say and does not inspect any call or message.

## On a phone

Browsers only allow the microphone on `https://` pages or on `localhost`, so a phone cannot use `http://<your-laptop-ip>:8080`. Use the live link instead: this repository publishes `public/` to GitHub Pages over HTTPS on every push (`.github/workflows/pages.yml`). Open it in Chrome on Android and use *Add to Home screen*: it installs like an app with the Awaaz icon.

For spoken Gujarati replies, Chrome on Android uses the phone's own voices; Google's text-to-speech engine includes Gujarati, and Microsoft Edge on a laptop often does too. When no voice exists for the language, replies are shown as text and the page says so.

## Honest limits

- **Speech recognition is the browser's.** Chrome and Edge send your audio to their speech service (Google or Microsoft) to recognise it. Awaaz itself has no server: entries and your budget stay in this browser's `localStorage`.
- **Internet is needed** for recognition in the browser, including Gujarati. Awaaz does not work offline in the browser.
- **Spoken replies depend on installed voices.** Many desktop browsers have a Hindi voice but no Gujarati one. In that case replies are shown as text and the page says so.
- **Firefox and Safari** lack full speech recognition. Use Chrome or Edge, or tap the keyboard icon to type.
- **Accents and noise** change what the browser hears. The read-back exists so a wrong amount is never saved silently.
- Categories come from keywords only. Anything unknown, such as a person's name, stays "Uncategorized" and is never guessed.

## Tests

```
npm test                       # node --test, no dependencies
```

Or open `/tests.html` in the browser: it runs the phrase table above and shows pass or fail for each line.

## Where this comes from

Awaaz is the voice layer of **DhanPath**, an offline-first Android budget app for India (Flutter). DhanPath reads bank SMS and UPI app notifications on the phone, keeps a daily budget, and stores everything on the device only. The language, number and intent logic here is a JavaScript port of the Awaaz module built into the DhanPath app (`lib/services/awaaz/`). In the app it uses Android's on-device speech recognition and text-to-speech, and confirmed entries go into the same ledger as the app's SMS and UPI transactions.

Plan: pilot with about 100 users in and around Rajkot, then ship Awaaz inside the DhanPath Android app.

## Layout

```
public/index.html      one screen: language picker, mic, read-back, confirm
public/js/awaaz.js     numbers, intents, replies, conversation (pure, tested)
public/js/app.js       browser speech in/out and storage
public/tests.html      phrase table run in the browser
tests/                 the same logic under node --test
docker-compose.yml     nginx serving public/ on port 8080
docs/pitch-deck.pdf    7-slide deck (source: docs/deck/deck.html)
docs/DEMO_SCRIPT.md    3-minute demo, line by line
docs/SUBMISSION.md     final checklist
```

MIT licence.
