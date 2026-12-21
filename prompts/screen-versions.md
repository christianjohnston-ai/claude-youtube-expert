# The four prompts, exactly as the video shows them

Shorter versions of the prompts in this folder, word for word from the video. Same steps, fewer guard rails. Run them in order, in one empty folder.

## Prompt 1: Find the experts

````text
I want to master [YOUR NICHE]. Search YouTube and the web for the 10 creators who teach it best: people with real results, not just views. For each one, give me the channel link, subscribers, what they teach, proof they've done it themselves, and how often they still post. Save the list to experts.md.
````

## Prompt 2: Pick the top three

````text
Read experts.md. My goal is [YOUR GOAL]. Do a deep analysis of every creator: use yt-dlp (install it if missing) to list their videos, then score each creator on proof of results, step-by-step teaching, how current it is and fit with my goal. Pick the top 3, explain why, list each one's 20 most useful videos, and save it to top3.md.
````

## Prompt 3: A team of sub-agents studies each channel

````text
Read top3.md. Launch one sub-agent per creator, all at the same time. Each one uses yt-dlp to download the English transcripts (no video) of that creator's 20 most useful videos, studies them, and writes research/[creator].md: their principles, step-by-step frameworks, rules, mistakes to avoid and real examples. Only what they actually teach.
````

## Prompt 4: Turn it into a skill

````text
Read everything in research/. Condense it into one Claude Code skill at ~/.claude/skills/[niche]-expert/SKILL.md with a name and a description of when to use it. Merge what the experts agree on, note where they disagree, and turn it into principles, playbooks and checklists an agent can follow. Put long detail in reference files beside it.
````
