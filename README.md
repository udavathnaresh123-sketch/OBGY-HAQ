# OBG HAQ — Clean Offline Prototype (2026-12-24)

Built from Bunny's OBG app (331 questions, 34 chapters, IDs obg-n preserved).
Storage keys unchanged (haq_obg_combined_state/prefs/imgs) — existing notes,
Done marks and traffic-light confidence survive. Export a JSON backup from
the old app first, import it here if anything looks missing.

## What changed
- Firebase / online database removed completely. Manual JSON export/import only.
- Obsidian dark (#0B0E14) default theme; all 9 reading themes kept.
- Traffic-light Easy/Med/Hard dots + filters, search, Detailed/Crisp/Revision
  notes, Apple-lyrics Stream, voiceover TTS (Speak-Clean expansions +
  natural-voice ranking) — all retained.
- NEW: Podcast + Revision MP3 player per question with script lyrics
  (line highlight synced to playback, tap a line to seek). Audio lives in
  audio/ as separate files, never embedded in the HTML.
- NEW: Installable offline PWA (manifest + service worker). "Download for
  Offline" caches the audio pack; played audios also cache automatically.
- iOS fixes: 100dvh, safe-area insets, playsinline audio.

## Test content injected
- Pre-eclampsia (obg-79), Atonic PPH (obg-105), Ectopic pregnancy (obg-52):
  podcast + revision scripts as notes/lyrics, audio in audio/.

## Deploy (GitHub Pages)
Upload this whole folder (index.html, sw.js, manifest.webmanifest, icons,
audio/) to the OBG repo. Open on iPhone Safari -> Share -> Add to Home Screen.
Open once online, tap Download for Offline on a test question, then test in
airplane mode.
