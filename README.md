# Counter check

A small phone app for shopkeepers in India. It answers one question each morning: **is the QR code on my counter still mine?**

Scammers sometimes paste their own payment code over a shop's. Save your genuine codes once, then scan your counter each day. A green tick means the code is yours. A red cross means remove it.

**Open it:** https://sashank321.github.io/counter-check/

- Works without internet after the first visit.
- English, Hindi and Telugu, with voice if the phone supports it.
- Six short spoken stories to practise spotting scams. Half are genuine.
- An optional daily reminder in the phone's calendar. It contains no shop details.
- No login. Saved codes stay on the phone, and the page is blocked from sending data anywhere.

## Before you rely on it

- This is a student trial version. No shopkeeper has tested it yet, and native speakers have not checked the Hindi and Telugu.
- Do the first save from your own payment app, not from the sticker on the counter. If a scammer's code is saved, the app will trust it.
- It checks only at the moment you scan. A code swapped later that day is not noticed until the next scan.
- It is not connected to or endorsed by NPCI, any bank or any payment app.

If money has gone to a scammer, call **1930** or use [cybercrime.gov.in](https://cybercrime.gov.in) quickly.

## Licences

The page uses [React](https://react.dev) (MIT, see `REACT-LICENSE.txt`) and [jsQR](https://github.com/cozmo/jsQR) (Apache 2.0, see `JSQR-LICENSE.txt`). `app.js` is a built file.
