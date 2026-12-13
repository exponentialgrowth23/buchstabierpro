# BuchstabierPro

BuchstabierPro is a German spelling and pronunciation trainer that runs in the browser. It is meant for learners who want to hear letters the German way, spell words on the phone (DIN 5009), and remember **der / die / das** with a simple memory palace.

There is no login and no server. Open the page, type or take the quiz, and everything stays in your browser.

**Open the live site:** [https://exponentialgrowth23.github.io/buchstabierpro/](https://exponentialgrowth23.github.io/buchstabierpro/)

Anyone with that link can use the trainer. No login is required. Your quiz score and memory palace stay on *their* computer, not on yours.

## What you can do

- Type a German word and hear each letter with its German name (A, Be, Tse, …).
- Spell a word slowly, say it at normal speed, or say it slowly at 0.65×.
- Insert **ä ö ü ß** and optionally turn `ae` / `oe` / `ue` / `ss` into umlauts and ß (with undo).
- See letter clusters such as *sch*, *ch*, *ei*, and *ie* with an English sound hint.
- Practise **phone spelling** with both older DIN 5009 names (Anton, Berta, …) and the 2022 city table (Aachen, Berlin, …).
- Take a **listening quiz**: hear a word letter by letter, type it, and get it checked.
- After a check, open the **English meaning** and the article (**der**, **die**, or **das**).
- Work through **1,300 everyday words**. Rare words start only after those are spelled correctly.
- Build a **memory palace** from quiz nouns:
  - **der** → burning mansion
  - **die** → frozen palace
  - **das** → zero-gravity room
  - Words of the same article are joined two at a time in one sentence, so the place reminds you of the group.

Quiz progress, recent words, and the palace are stored in this browser only (`localStorage`). They are not uploaded.

## How to use it

1. Open the live site, or open `index.html` in Chrome or Edge.
2. For German letter names, install a **German (Germany)** text-to-speech voice, then reload:
   - **Windows:** Settings → Time & language → Language & region → Add German (Germany) with text-to-speech.
   - **Mac:** System Settings → Accessibility → Spoken Content → Manage Voices → German.
3. Type a word, or start **Listening quiz**.
4. After a quiz word is checked, use **Show English meaning**, then look at **Memory palace** below the quiz.

Keyboard: **Enter** says the word, **Ctrl/⌘ + Enter** spells it, **Esc** clears the field.

## Run it on your computer

This project is a single file. Clone the repository and open `index.html`:

```bash
git clone https://github.com/exponentialgrowth23/buchstabierpro.git
```

No build step and no `npm install`.

## Project layout

```
index.html   # the whole app (HTML, CSS, and JavaScript)
README.md    # this file
```

## License

Use and share this trainer for personal learning. The German word list is a study aid, not a full dictionary.
