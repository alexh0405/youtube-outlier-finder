# YouTube Outlier Finder (Claude Code Skill)

Ein Claude Code Skill, der YouTube-Videos zu einem Keyword durchsucht und **Outlier** identifiziert — Videos, die dramatisch mehr Views bekommen als der Durchschnitt. Nützlich für Content-Recherche, Titelanalyse und Trendentdeckung.

## Was der Skill macht

- **Keyword Mode:** YouTube nach einem Begriff durchsuchen → Outlier-Report mit den stärksten Videos
- **Client Research Mode:** Referenz-Kanäle eines Kunden analysieren, Keywords aus deren Top-Videos extrahieren, Related Videos finden, Outlier identifizieren

Beide Modi liefern formatierte Markdown-Reports mit Views, Views/Tag (Velocity), Engagement-Daten und direkten Links.

## Voraussetzungen

- **Python 3.7+**
- **yt-dlp** (optional, als Fallback wenn kein API-Key):
  ```bash
  pip install yt-dlp
  ```
- **YouTube Data API v3 Key** (optional, aber empfohlen für bessere Ergebnisse):
  1. [Google Cloud Console](https://console.cloud.google.com/) öffnen
  2. Neues Projekt erstellen (oder bestehendes nutzen)
  3. YouTube Data API v3 aktivieren
  4. API Key generieren unter "Anmeldedaten"
  5. Als Umgebungsvariable setzen:
     ```bash
     export YOUTUBE_API_KEY="AIza..."
     ```

**Ohne API-Key:** Der Skill nutzt automatisch yt-dlp als Fallback (kein Quota, etwas langsamer, weniger Ergebnisse).

## Installation

1. Dieses Repo klonen:
   ```bash
   git clone https://github.com/alexh0405/youtube-outlier-finder.git
   ```

2. Den Ordner nach `.claude/skills/` kopieren:
   ```bash
   cp -r youtube-outlier-finder ~/.claude/skills/youtube-outlier
   ```
   *Oder den Pfad deines Claude-Code-Workspace verwenden.*

## Nutzung

In Claude Code einfach sagen:

> „Finde YouTube Outlier zu [Keyword]"
> „YouTube Outlier für 'ETF Anlage' in den letzten 60 Tagen"
> „Was sind die stärksten Videos zu 'Aktienanalyse' auf YouTube?"

Oder direkt die Scripts aufrufen:

```bash
# Mit API-Key (empfohlen)
python3 scripts/fetch_youtube.py --query "ETF Anlage" --days 90 --api-key "$YOUTUBE_API_KEY" --output /tmp/youtube_raw.json
python3 scripts/analyze_outliers.py --input /tmp/youtube_raw.json --multiplier 1.5 --top 20

# Nur mit yt-dlp (kein API-Key)
python3 scripts/fetch_youtube_ytdlp.py --query "ETF Anlage" --days 90 --count 100 --output /tmp/youtube_raw.json
python3 scripts/analyze_outliers.py --input /tmp/youtube_raw.json --multiplier 1.5 --top 20

# Client Research Mode (analysiert Referenz-Kanäle eines Kunden)
python3 scripts/research_pipeline.py --client mein-kunde --keyword "Aktienanalyse" --days 60
```

## Parameter

| Parameter | Default | Beschreibung |
|-----------|---------|--------------|
| `--days N` | 90 | Suchzeitraum in Tagen |
| `--multiplier X` | 1.5 | Outlier-Schwelle als Vielfaches des Medians |
| `--top N` | 30 | Maximale Anzahl Outlier im Report |
| `--api-key KEY` | — | YouTube Data API Key (alternativ: `YOUTUBE_API_KEY` env) |

## Output-Beispiel

```markdown
# YouTube Outlier Report: ETF Anlage

**Analysezeitraum:** Letzte 90 Tage
**Videos analysiert:** 150
**Median Views:** 12,450
**Outlier-Schwelle:** 18,675 (1.5x Median)
**Outlier gefunden:** 8

## Outlier-Videos

### 1. Diese 3 ETFs machen 90% der Deutschen falsch
- **Kanal:** FinanzTipp
- **Views:** 485,200 | **Views/Tag:** 5,391 (43x Median)
- **Outlier-Multiple:** 39x
- **Veröffentlicht:** 2024-10-15 (90 Tage her)
- **Link:** https://youtube.com/watch?v=...
```

## YouTube API Quota

Die YouTube Data API v3 hat ein Tages-Budget von 10.000 Units:

| Operation | Kosten |
|-----------|--------|
| `search.list` | 100 Units |
| `videos.list` | 1 Unit / 50 Videos |
| `playlistItems.list` | 1 Unit |

Ein normaler Keyword-Search-Run kostet ~300 Units → ~33 Runs pro Tag möglich.

## Client Research Mode

Für den Client Research Mode braucht das Script eine Konfigurationsdatei:

```
research/clients/<client-slug>/
├── config.json
└── reference-channels/
    └── channels.json    ← Array mit Referenz-Kanälen
```

**channels.json Format:**
```json
[
  {
    "channelId": "UCxxxxxxxxxxxxxxxx",
    "name": "Kanalname",
    "handle": "@handle",
    "subscribers": 50000
  }
]
```

## Verzeichnisstruktur

```
youtube-outlier-finder/
├── README.md
├── SKILL.md                    ← Skill-Definition für Claude Code
└── scripts/
    ├── fetch_youtube.py        ← YouTube API Fetcher (bevorzugt)
    ├── fetch_youtube_ytdlp.py  ← yt-dlp Fallback Fetcher
    ├── analyze_outliers.py     ← Outlier-Berechnung + Report-Generator
    ├── research_pipeline.py    ← Client Research Mode (4-Schritte-Pipeline)
    ├── channel_search.py       ← Kanal-Durchsuchung + Keyword-Extraktion
    └── fetch_related.py        ← Related Videos via Title-basierte Suche
```
