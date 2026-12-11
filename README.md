# Samantha · Local AI News Briefing

> **Status:** Work in Progress (WIP). Full setup instructions will be added once scoring calibration and automation are complete.

Samantha is a privacy-focused, local news aggregator that fetches articles from RSS feeds, scores and summarizes them based on personal interests using a local LLM (**Ollama / Qwen2.5:latest**), and outputs a dark-themed static HTML briefing.

## Screenshots

<img width="2522" height="1216" alt="image" src="https://github.com/user-attachments/assets/d86d4dde-504e-44ac-9345-abfb6b37f4b1" />

## Tech Stack

* **Backend / Pipeline:** Python, `feedparser`, `trafilatura`, `PyYAML`, `requests`
* **Local LLM:** Ollama (`qwen2.5:latest`)
* **Database:** SQLite (`bulten.db` — incremental processing & deduplication)
* **Frontend:** Static HTML/CSS/JS generated via `Jinja2`

## What's Been Built So Far

* RSS ingestion pipeline with `url_hash`-based deduplication.
* Incremental execution backed by SQLite (`bulten.db`) so previously fetched items are skipped on subsequent runs.
* Local JSON scoring and bullet-point summarization pipeline using Ollama (`qwen2.5:lateset`), tuned to prevent token repetition loops.
* Eye-friendly dark-themed HTML briefing interface (`#942637` and `#fff8f2` palette).
* Client-side category filters, live search, and `localStorage`-based read tracking ("Mark as read" / "Hide read").

## Roadmap

Planned features and improvements are tracked in the **Issues** tab.
