VERIFY: RESOLVED
P0-1 RESOLVED configs/zenodo_10124955.json subject_regex "/(S[DT]_\d+)_" + subjects_expected 8; bids has sub-SD1..SD4, sub-ST1..ST4, each with exactly 3 files (one per task); events per file match the task folder (steps / LeanL,LeanR / BWA); README "subjects: 8", 24 of 24 recordings.
P1-1 RESOLVED task_regex "^[^/]+/([^/]+)/"; files are task-Alternatestairtouching / task-Leaning / task-Walking; README Tasks line lists the three labels; no task-unknown file.
P1-2 RESOLVED group_regex "/(S[DT])_\d+_"; participants.tsv has 8 rows with group SD x4 / ST x4 (no task rows); participants_note explains the prefix is undefined by the release and does not assert DCD/TD values.
STATE last line gated_ok (2026-11-05T02:35:40Z).
