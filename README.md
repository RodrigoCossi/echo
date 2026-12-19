# Echo — your English, your voice

Every time you open the app, it shows a new phrase of the day in English. You read it out loud and get, right away:
- the phrase spoken with American pronunciation, in your own voice, cloned from your recording;
- the words you skipped, swapped or added;
- where your reading went wrong: highlighted words, the sounds you missed, and a tip for each one.

Nothing is stored: recordings disappear when you close the app. Only your API keys are saved, on your device.

## 1. Publish it (HTTPS required)

Phone browsers only allow the microphone on an https address, so you can't just open the file on your phone. The free way, with no new account, is GitHub Pages:

1. On GitHub, create an empty public repository, for example `echo`.
2. Upload the files in this folder to it.
3. In Settings → Pages, choose *Deploy from a branch*, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the app is live at `https://YOUR-USERNAME.github.io/echo/`.

## 2. Install it on your phone

- **Android (Chrome)**: open the link → ⋮ menu → *Install app*.
- **iPhone (Safari)**: open the link → Share button → *Add to Home Screen*.

## 3. API keys (in the app's Settings)

| Service | What it does | Free? |
|---|---|---|
| Gemini (aistudio.google.com) | Listens to your audio, checks your reading and points out pronunciation mistakes | Yes |
| Fish Audio (fish.audio) | Clones your voice and speaks the corrected phrase | Yes, free model with fair use |
| ElevenLabs (optional) | Alternative to Fish Audio | Speech is free; cloning needs the Starter plan |
| Azure Speech (optional) | Measured score for each sound instead of an estimate | Yes, 5 hours a month on the F0 plan |
| Anthropic (optional) | Use Claude instead of Gemini | No |

After pasting your keys, tap **Test keys**.

## How voice cloning works

With Fish Audio, each request carries your recording and its transcript. The service uses that audio only for that request to speak the corrected phrase in your voice, and keeps no clone. Longer recordings (10 to 30 seconds) give a closer clone. The clone may keep a little of your accent. On the free model, Fish Audio may use requests to improve its models.

## Your keys stay with you

Your API keys are saved only on your own device, inside the app. They are never sent to anyone else or shared between users; the app sends each key only to its own service.
