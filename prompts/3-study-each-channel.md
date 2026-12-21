Read top3.md. First download the transcripts yourself, then launch the sub-agents.

1. For each creator in top3.md, take the 20 videos it lists (if it lists none, pick the 20 most useful for my goal from the channel's video list).
2. Download their English transcripts without the video, with yt-dlp (install it if missing). Go slowly, because YouTube blocks fast downloads: one creator after another, one video at a time, never two downloads at once:
   yt-dlp --skip-download --write-subs --write-auto-subs --sub-langs en --sub-format vtt --sleep-subtitles 8 --sleep-requests 2 -o "transcripts/[CREATOR]/%(title)s.%(ext)s" "VIDEO_URL"
   If yt-dlp says "HTTP Error 429: Too Many Requests", stop downloading at once (retrying makes the block last longer), keep what you have, and tell me which videos are missing. I can ask you to fetch them in a few hours.
3. Then launch one sub-agent per creator, all running at the same time. Each sub-agent reads every transcript of its creator in full.
4. Each sub-agent writes research/[CREATOR].md with:
   - Their core principles (what they believe and why)
   - Their step-by-step frameworks and processes, in order
   - Their rules of thumb, numbers and checklists
   - The mistakes they warn about
   - Real examples and case studies they give
   - Where they disagree with common advice
   Only what they actually teach. No filler, nothing invented, no generic advice.

When all three are done, tell me what each file covers in two lines.
