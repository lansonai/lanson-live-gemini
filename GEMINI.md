# Lanson Live

Ultra-fast AI transcription (100×+ real-time speed) for the connected account only (`live:read`).

## Tools

- `list_recent_sessions` — browse recent Live sessions first.
- `search_transcripts` — keyword search over titles/summaries/transcript text (recent window only; a miss is not proof an older session does not exist).
- `get_transcript` — full transcript by session id from list/search.
- `transcribe_audio` — submit http(s)/file/base64 audio or video, or poll `job_id`; clarify if no source was provided.
- `get_profile` — identify the connected account.

## Rules

- Only the connected user’s Live sessions and transcription jobs. No other products, no other users, no delete.
- Attribute decisions only when the transcript states them.
- When reporting timings from `transcribe_audio`, distinguish `asr_ms` (ASR) from `review_ms` (end-to-end with refinement).
