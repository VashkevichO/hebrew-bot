# Hebrew Learning Telegram Bot ([@hebrewVO_bot](https://t.me/hebrewVO_bot))

A Telegram bot for learning **Hebrew from scratch**: alphabet, words, roots, verbs, sentences and everyday dialogues.
Russian-speaking learners are the target audience, so the bot's interface is in Russian.

> **Status:** live in Telegram, used by real learners.
> This is also my QA portfolio project: tests, test strategy and CI are developed here step by step.

---

## Features

**Learning path:** letters → words & roots → parts of speech → speech

- **Alphabet:** 31 letters with audio, handwritten forms, quizzes
- **Words & roots:** "Build a word" (274 words), root catalog (39 roots), root search inside a word
- **Verbs:** 25 verbs, present-tense conjugation drills
- **Speech:** 6 survival dialogues (weekly cycle, audio, translation), "Build a sentence" (22 exercises)
- **Progress:** points and streaks stored in SQLite

---

## Quick start

```bash
git clone https://github.com/VashkevichO/hebrew-bot.git
cd hebrew-bot
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # then put your BOT_TOKEN from @BotFather into .env
python bot.py
```

---

## Tests

**60 automated tests (pytest)**, all in `tests/`:

| File | What it covers |
|---|---|
| `test_roots.py` | Root search in words and texts: final letters (ם→מ), vowel letters ו/י, prefixes, stop words, false positives |
| `test_verbs_sentences.py` | Verb conjugation, sentence exercises, reference sections |
| `test_dialogues.py` | Dialogue catalog, weekly cycle, SQLite tables |

Run them:

```bash
pytest -v
```

Testing approach:
- **Data-driven tests** with `@pytest.mark.parametrize` — positive, negative and boundary cases in one table
- **Isolated database:** each test gets its own temporary SQLite DB through a fixture (`tmp_path` + `monkeypatch`), so tests never touch real user data
- **Smoke check** of data files and audio paths: `python scripts/tests.py` (needs generated audio assets)

Planned: API tests for the Telegram Bot API, LLM evaluation tests, CI with GitHub Actions.

---

## How root search works

A Hebrew root (e.g. `ה.ל.ך`) is searched as a **subsequence**, not a substring: root letters must appear in order, with only the vowel letters `ו/י` allowed between them (`הולך`, `שלום`). Up to two prefix letters are allowed (`נשמע` → `ש.מ.ע`). Final letter forms are normalized, and a stop list filters out function words and loanwords to avoid false matches.

---

## Project structure

```
hebrew-bot/
├── bot.py                 # entry point: commands, menus, quizzes
├── dialogue_handlers.py   # dialogues and roots
├── training_handlers.py   # verb and sentence drills
├── utils/                 # business logic: roots, verbs, sentences, dialogues, database, TTS
├── data/                  # JSON content: alphabet, words, roots, verbs, dialogues, exercises
├── tests/                 # pytest tests
├── scripts/               # smoke check and helper scripts
├── generate_*.py          # audio generators (edge-tts)
└── pytest.ini             # pytest configuration
```

---

## Tech stack

Python 3 · python-telegram-bot · SQLite · edge-tts (Hebrew speech synthesis) · Pillow · pytest

---

## Roadmap

- **Quality:** Telegram Bot API tests, CI pipeline, test reports
- **AI:** LLM-generated exercises with automated evaluation (accuracy, hallucinated words, safety)
- **Learning:** spaced repetition, new dialogues, level-2 vocabulary

---

## License

- Code: MIT
- Gveret Levin font: SIL Open Font License (OFL)