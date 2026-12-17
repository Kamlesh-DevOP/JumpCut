# JumpCut Backend

## External Puzzle Cron

An external scheduler can request generation of the upcoming puzzle slot:

```sh
curl -X POST https://your-backend.example.com/api/v1/internal/puzzles/generate \
  -H "X-Cron-Secret: your-long-random-secret"
```

Schedule this request every 15 minutes with a timeout long enough for generation
(at least 15 minutes).
The endpoint generates the next configured slot only when one or more of the
four language puzzles are absent. Repeated requests safely return
`already_generated`, and a simultaneous request returns `already_running`.

Required backend variables:

```sh
PUZZLE_CRON_SECRET=
PUZZLE_PYTHON_BIN=python3
PIPELINE_DIRECTORY=/absolute/path/to/jumpcut/pipeline
PUZZLE_INTERVAL_MINUTES=15
MOVIE_CACHE_REFRESH_HOURS=168
RECENT_START_AVOIDANCE_HOURS=3
```

The host must also have Python 3.11+ and the packages in
`pipeline/requirements.txt` installed. The pipeline directory must be writable
so its `cache/` data can persist between runs.

The scheduler frequency controls how often availability is checked. Change
`PUZZLE_INTERVAL_MINUTES` on the backend to a positive divisor of 60 (such as
`5`, `10`, `15`, or `30`) to change the actual puzzle cadence. Keep the
external scheduler running at that cadence or more frequently.

The pipeline refreshes its TMDB Discover movie pool when the cached pool is at
least `MOVIE_CACHE_REFRESH_HOURS` old. It checks this on each generation run,
so the refresh happens on the first puzzle slot after the configured age is
reached. The default is `168` hours (7 days). Existing cast data remains cached and is
only fetched for newly discovered movies.

`RECENT_START_AVOIDANCE_HOURS` controls how long a start movie is avoided after
it was used. The default is `3` hours. Selection checks prior puzzle slots in
Supabase for the same language and excludes those movies completely. It checks
unused candidates until it finds a valid puzzle; if none work, generation fails
instead of repeating a recent start. Both settings are read by the Python
process launched by the backend, so set them on the Render backend service
alongside `PUZZLE_INTERVAL_MINUTES`.
