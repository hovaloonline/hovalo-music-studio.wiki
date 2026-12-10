# Projects, drafts and albums

## Home workspace

Home shows current projects, draft history and an album wizard. Create a composition to open the preparation form. Draft changes are saved locally; the history retains up to 30 snapshots. Use Save, Undo, Redo or Restore to manage changes, and Export draft to keep a JSON copy outside the extension.

## Album planning

Enter the album title, a track list with one title per line, and the shared musical style. Optional SOUND DNA, mood, instruments and arrangement fields help build the style prompt. Specify the duration or leave it unchanged. Choose instrumental for tracks without lyrics. Export the album JSON or create a local queue for review. Only use external-service integration where explicitly permitted.

### Album file format

The import parser uses schema `suno.album.v1`. Albums contain 1–200 tracks. Each track needs a unique title, and optional per-track fields override defaults. Import checks limits without silently truncating content.

```json
{
  "schema": "suno.album.v1",
  "album": "Example instrumental album",
  "defaults": {
    "style": "calm instrumental ambient, soft piano",
    "instrumental": true,
    "duration": 180
  },
  "tracks": [
    { "number": 1, "title": "First light" },
    { "number": 2, "title": "Quiet horizon" }
  ]
}
```

The parser checks numbered titles (100 characters), styles (999), lyrics (4999), excluded styles (999), and duration (0 or 10–360 seconds, increments of five). Instrumental tracks must not contain lyrics. Optional advanced parameters are validated, but availability in an external service is not guaranteed.

## Studio catalog and results

Store prompts, tracks, albums and artist profiles in the local catalog. Use search and filters, export the catalog, and import compatible files. Link result versions manually, save notes, choose a preferred version and record actual credits manually. Export results and queue backups before major updates.

[Back to documentation](Home.md)
