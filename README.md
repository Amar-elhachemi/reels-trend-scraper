# 🎬 Reels Trend Scraper

**Scrape trending Instagram hashtags and auto-generate Reels content briefs** — hooks, captions, CTAs, best posting times, and audio suggestions — saved as clean JSON + Markdown files.

Built for content creators who want a repeatable, data-informed workflow instead of guessing what's trending.

---

## Features

- 🔍 Scrapes related hashtags from public sources for any niche
- 🏷️ Scores and ranks tags by relevance (not just popularity)
- ✍️ Generates ready-to-use content briefs: hook, caption, CTA
- 🕐 Recommends best posting times based on engagement data
- 🎵 Suggests trending audio strategies per niche
- 💾 Exports to **JSON** (for automation) + **Markdown** (for human use)
- ⚙️ Fully configurable via CLI flags

---

## Installation

```bash
git clone https://github.com/yourhandle/reels-trend-scraper.git
cd reels-trend-scraper
pip install httpx beautifulsoup4 rich typer
```

---

## Usage

```bash
# Generate 5 gaming briefs (default)
python reels_trend_scraper.py --niche gaming --count 5

# Generate 10 fitness briefs, save to custom directory
python reels_trend_scraper.py --niche fitness --count 10 --output ./my_briefs

# JSON only (skip Markdown)
python reels_trend_scraper.py --niche tech --json-only

# Slow down requests (be polite to servers)
python reels_trend_scraper.py --niche food --delay 3.5
```

### Supported Niches
| Flag | Tags seeded from |
|------|-----------------|
| `gaming` | gaming, esports, pcgaming, streamer, fps, rpg... |
| `fitness` | gym, workout, fitfam, bodybuilding... |
| `tech` | coding, AI, developer, cybersecurity... |
| `food` | foodie, recipe, mealprep, homecooking... |

Any other string works too — it'll use it as a raw hashtag seed.

---

## Output

Each run creates timestamped files in your output directory:

```
briefs/
├── brief_gaming_20240610_143022.json
├── brief_gaming_20240610_143022.md
└── ...
```

**Markdown preview:**
```
## ✅ Hook
Stop scrolling — this changed how I play gaming forever.

## 📝 Caption
I've been in the gaming space for a while...

## 🏷️ Top Hashtags
#gaming #esports #pcgaming #gamingclips #gamingsetup ...
```

---

## Roadmap

- [ ] Instagram Graph API integration for real post counts
- [ ] Audio trend fetching from Reels Explore
- [ ] Google Trends cross-reference for hashtag velocity
- [ ] Notion / Google Sheets export

---

## License

MIT — use it, fork it, build on it.
