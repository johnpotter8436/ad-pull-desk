# ad-pull-desk — live browser + downloader for the WinningAds library (28 Nov 2026)
LIVE https://johnpotter8436.github.io/ad-pull-desk/ · repo github.com/johnpotter8436/ad-pull-desk (Bob: own git, separate from everything). Served from branch **gh-pages** (fine-grained token can't call the Pages API → pushing a gh-pages branch auto-enabled Pages). Push BOTH: `git push <url> main main:gh-pages`. Token /root/.config/github/johnpotter8436.json (copied from Gitku D1 connections).
- ONE static index.html, no server. Browser queries winningads' public Supabase (huqufqvgioiblzrwlops, publishable key, table `ads`) live — CORS open; media from media.winningads.tv (CORS *).
- Filters: keyword (search_tsv wfts + landing/brand/headline ilike), category (+Uncategorised), media type, sort (recently pulled / newest on Meta / longest running / most variations / page likes), format tag, audience tag, pulled window, Meta start window, min variations, CTA, placement, active. Filters persist in the URL hash.
- Cards: hover = muted preview, click = player + full text + landing + Meta Ad Library links + tags (click tag = filter).
- Downloads: "Choose PC folder" (Chrome/Edge File System Access) → files saved to <folder>/<Category>/<ad id>.mp4 + _info/<ad id>.json, 4 parallel, skips files already there; without a folder = browser Downloads. "✓ on PC" remembered in localStorage.
- "Pull new": checks newest created_at every 5 min; badge = count added since your last pull; click loads them.
- Study numbers / dashboard: ../winningads-study.
