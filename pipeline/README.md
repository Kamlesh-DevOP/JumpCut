# JumpCut Pipeline

This pipeline generates one puzzle per supported language for each configured
UTC slot and writes the results to Supabase.

## Setup

```sh
cd pipeline
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Fill in `.env` with:

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `TMDB_API_KEY`

## Run

Dry-run without writing to Supabase:

```sh
python generate_puzzle.py --dry-run
```

Generate for a specific configured slot:

```sh
python generate_puzzle.py --slot 2026-11-12T12:15:00Z --dry-run
```

Write to Supabase:

```sh
python generate_puzzle.py
```

The script caches TMDB Discover and cast responses under `pipeline/cache/`.
The cast cache includes the full acting cast, matching the game API. It uses a
versioned filename so older caches that retained only 15 cast members are not
reused when computing optimal paths.
Set `MOVIE_CACHE_REFRESH_HOURS` (default `168`, or 7 days) to refresh the Discover movie
pool after that many hours; the check happens on each generator run. Cast
responses remain cached, with new movie casts fetched as needed. Set
`RECENT_START_AVOIDANCE_HOURS` (default `3`) to avoid start movies used in the
same language during the preceding window. The production generator excludes
recent starts completely and searches the remaining candidates; a dry run
without Supabase credentials skips that rotation.

Without `--slot`, the generator publishes the next configured UTC slot. In
production, an external scheduler calls the protected backend generation
endpoint; see `backend/README.md` for its required environment and request
format.
