# daily-1-percent

One short brief every morning at 5 AM: one English word, one French word, and one micro-habit to get 1% better.

## Layout

- `posts/YYYY/MM/YYYY-MM-DD.md`: one file per day, the full brief.
- `words.md`: running index of every word and micro-habit already used, newest at the bottom. The daily run reads it first so nothing repeats, and uses it to build the review questions.

- `lighting/log.md`: running log of the daily lighting foresight brief, one row per signal. `lighting/briefs/YYYY/MM/YYYY-MM-DD.md` holds each full brief. A separate daily run owns this folder.
- `index.html`: the landing page, with two tabs. "Daily 1%" shows the latest brief and an archive pane of previous ones. "Lighting" reads `lighting/log.md` for the searchable signal log and shows each day's lighting brief. It has no build step: it reads `words.md` for the list of days and fetches each post's Markdown, so a new day appears as soon as its post and index row are committed. It must be served over HTTP (GitHub Pages, or `python3 -m http.server` locally), not opened as a file. `.nojekyll` keeps GitHub Pages serving the raw Markdown.

## Brief format

1. **Review**: two recall questions on words from 1, 3 and 7 days ago (answers at the bottom).
2. **English word**: definition, example, a near-synonym and the nuance between them.
3. **Mot français**: définition, phrase d'exemple, short English gloss.
4. **Micro-habit (1% today)**: one action of five minutes or less, themed by weekday.
5. **Use it**: use both words once today.

Weekday themes: Monday body, Tuesday craft, Wednesday money, Thursday relationships, Friday learning, Saturday home, Sunday reflection.
