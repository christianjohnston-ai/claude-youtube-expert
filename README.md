# Turn YouTube's best teachers into a Claude Code skill

These are the four prompts from my video. Run them in order in Claude Code and you end up with a skill built from what the three best YouTube teachers in your niche actually teach. Every prompt has a Copy button.

Page with a Copy button on every prompt: https://christianjohnston-ai.github.io/claude-youtube-expert/

![The four-step board from the video: prompts 1, 2 and 3 checked off, prompt 4 lit up.](assets/board.jpg)

## What you'll have at the end

A skill folder that makes any Claude Code session an expert in your niche. It's built from the videos of the top 3 YouTube teachers in it: what they believe, their step-by-step methods, their rules and the mistakes they warn about.

- Time: About 45 minutes in my test, most of it waiting on sub-agents and downloads
- Cost: Nothing on top of your Claude plan, but it's heavy: the sub-agents read about 60 transcripts. On Pro you may hit your usage limit during prompt 3. yt-dlp, the tool that downloads the transcripts, is free.
- Where it goes: `~/.claude/skills/<niche>-expert/` on your computer, so every project can use it.

## Before you start

- Claude Code on a paid Claude plan (Pro or Max).
- One empty folder. Run all four prompts there, in order. One Claude Code session is fine, or a new one for each prompt.
- Your niche and your goal. They replace `[YOUR NICHE]`, `[YOUR GOAL]` and `[WHAT YOU WANT TO BE ABLE TO DO]` in the prompts (on the page, two boxes do it for you).
- Nothing else to install. Prompts 2 and 3 install yt-dlp (the free tool that downloads YouTube transcripts) if it's missing.

1. Make an empty folder and open Claude Code in it: `mkdir my-expert && cd my-expert && claude`
2. Copy prompt 1, paste it in and press Enter. Wait until it says it saved experts.md.
3. Do prompts 2, 3 and 4 the same way, in the same folder.

Placeholders that start with YOUR or WHAT YOU, like `[YOUR NICHE]` and `[YOUR GOAL]`, are yours to fill in before you paste. The others (`[creator]`, `[CREATOR]`, `[niche]` and the description line in prompt 4) are filled in by Claude Code itself. On the page, two boxes fill yours in for you.

## Prompt 1: Find the experts

> From the video: "Your AI is going to find all of the experts in your domain."

Also as a file: [prompts/1-find-experts.md](prompts/1-find-experts.md)

````text
I want to become an expert in [YOUR NICHE]. My goal: [WHAT YOU WANT TO BE ABLE TO DO].

Find the 10 YouTube creators who teach this best. Search YouTube and the web (Reddit threads, "best channels for ..." lists, podcasts they appear on) so you find the people practitioners actually recommend, not just the biggest channels.

Only include someone if they show real results of their own: a business they run, clients, numbers, a portfolio. Skip pure commentators and channels that only repost other people's ideas.

For each creator give me:
- Name and channel link (the @handle URL)
- Subscribers and roughly how many videos
- What they teach, in one line
- Proof they have done it themselves
- How often they still post, and their most recent upload date

Save the list to experts.md in this folder, best first.
````

<details><summary>The exact one from the video</summary>

Shorter, same steps. Use this one if you screenshotted the video and want the same words.

````text
I want to master [YOUR NICHE]. Search YouTube and the web for the 10 creators who teach it best: people with real results, not just views. For each one, give me the channel link, subscribers, what they teach, proof they've done it themselves, and how often they still post. Save the list to experts.md.
````

</details>

**What you should see after:** A file called experts.md in your folder: 10 creators, best first, each with their channel link, what they teach, their proof and when they last posted.

````text
- **Channel:** https://www.youtube.com/@heyDominik
- **Size:** 232K subscribers, about 540 videos
- **Teaches:** No-hype Instagram content systems (Reels, the algorithm, offers) that turn Instagram into a revenue channel for coaches, consultants and experts.
````

Took 14 minutes (5 in a second run) in my test.

## Prompt 2: Pick the top three

> From the video: "The AI is going to do a deep analysis on these different creators and pick the top three so that you can accomplish your goals."

Also as a file: [prompts/2-pick-the-top-three.md](prompts/2-pick-the-top-three.md)

````text
Read experts.md. My goal is: [YOUR GOAL].

Do a deep analysis of every creator on the list:
1. Use yt-dlp to list each channel's videos with titles and view counts, newest first (install yt-dlp with pip or brew if it is missing). Example: yt-dlp --flat-playlist --print "%(view_count)s views | %(title)s | %(url)s" "https://www.youtube.com/@HANDLE/videos"
2. Look at what they actually teach: their most viewed videos and their last 20 uploads.
3. Score each creator from 1 to 10 on:
   - Proof: do they show real results of their own?
   - Teaching: step-by-step and specific, or vague motivation?
   - Current: is it still true today?
   - Fit: how directly does it help with my goal?
4. Pick the top 3. For each, write why they made it and which 20 videos are most worth studying for my goal (title and link).

Save the result to top3.md.
````

<details><summary>The exact one from the video</summary>

Shorter, same steps. Use this one if you screenshotted the video and want the same words.

````text
Read experts.md. My goal is [YOUR GOAL]. Do a deep analysis of every creator: use yt-dlp (install it if missing) to list their videos, then score each creator on proof of results, step-by-step teaching, how current it is and fit with my goal. Pick the top 3, explain why, list each one's 20 most useful videos, and save it to top3.md.
````

</details>

**What you should see after:** top3.md: the three it picked, why each one made it, and the 20 videos of theirs most worth studying for your goal, with links.

````text
| 1 | **heyDominik** | 8 | 9 | 9 | 10 | **36** | All 20 recent uploads are about Instagram, and several are about getting clients, e.g. "I Studied 1,139 Instagram Accounts, These Get REAL Clients" and "This Boring Instagram Plan Can Scale Her to $78K/m". Descriptions have chapters that walk through real profiles. Most-viewed: "I Studied 1,000 Hooks..." (910K). Weakness: lots of algorithm-news videos, and many titles from 2020-22 are outdated. |
| 2 | **Brock Johnson (Build Your Tribe)** | 8 | 8 | 10 | 9 | **35** | All 20 recent uploads are about Instagram and Reels: format vs. hook tests from his own account, Trial Reels methods, ManyChat DMs, SEO. Includes "Best Instagram Marketing Strategy For Small Business 2026" and a 3h55m masterclass (Nov 2026). Weakness: clickbait titles, some AI-tool and guest filler. |
| 3 | **Kallaway** | 8 | 10 | 8 | 7 | **33** | The most-viewed teaching on the list: storytelling (3.2M), algorithms (1.4M), hooks (1.3M, 930K). Each video gives a named, step-by-step framework. Recent uploads drift toward personal brands and AI, and he covers every platform, not just Instagram. |
````

Took 4 minutes in my test.

## Prompt 3: A team of sub-agents studies each channel

> From the video: "This prompt will make your AI deploy a team of sub agents who will go analyze and watch each one of these channels and condense all of the learnings into their respective documents."

Also as a file: [prompts/3-study-each-channel.md](prompts/3-study-each-channel.md)

````text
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
````

<details><summary>The exact one from the video</summary>

Shorter, same steps. Use this one if you screenshotted the video and want the same words. Careful with this one: it downloads all the transcripts at once, and YouTube blocked my test run for hours when I did that. The full version above downloads slowly to avoid it.

````text
Read top3.md. Launch one sub-agent per creator, all at the same time. Each one uses yt-dlp to download the English transcripts (no video) of that creator's 20 most useful videos, studies them, and writes research/[creator].md: their principles, step-by-step frameworks, rules, mistakes to avoid and real examples. Only what they actually teach.
````

</details>

**What you should see after:** A research folder with one file per creator (their principles, frameworks, rules, mistakes and examples) and a transcripts folder with what it downloaded. It ends with two lines on what each file covers. In my test YouTube blocked the downloads partway through (see If something breaks), and the research still came out of 48 of the 60 videos.

````text
1. **Three algorithm stages** [#18]:
   - **Stage 1, "No data":** views are flat and non-follower reach is low. This also happens to experienced creators who post inconsistently, which he calls "algorithm Alzheimer's". He cites Mosseri: if you don't post for a month or two, Instagram deletes data and it takes a while to ramp back up.
   - **Stage 2, "Confused":** results swing up and down and feel random because the content is all over the place.
````

Took 17 minutes in my test.

## Prompt 4: Turn it into a skill

> From the video: "It forces the AI to condense all of that knowledge and all of those learnings into what's called a skill so that future AI agents can become a domain expert in whatever your niche is."

Also as a file: [prompts/4-make-the-skill.md](prompts/4-make-the-skill.md)

````text
Read every file in research/. Condense all of it into one Claude Code skill so that any future agent becomes an expert in [YOUR NICHE].

Create ~/.claude/skills/[niche]-expert/SKILL.md (personal skills work in every project) starting with this header:
---
name: [niche]-expert
description: [one or two sentences: what this skill knows and exactly when an agent should use it]
---

In SKILL.md:
1. Core principles: what the experts agree on, in plain words.
2. Playbooks: step-by-step processes an agent can follow for the most common tasks in [YOUR NICHE].
3. Rules and checklists: the numbers, thresholds and do/don't lists.
4. Mistakes to avoid.
5. Where the experts disagree, and when each approach fits.

Keep SKILL.md under 500 lines. Put long detail (full frameworks, examples, each expert's notes) in reference files in the same folder and link them from SKILL.md.

When you are done, show me the skill's description and the list of files you created.
````

<details><summary>The exact one from the video</summary>

Shorter, same steps. Use this one if you screenshotted the video and want the same words.

````text
Read everything in research/. Condense it into one Claude Code skill at ~/.claude/skills/[niche]-expert/SKILL.md with a name and a description of when to use it. Merge what the experts agree on, note where they disagree, and turn it into principles, playbooks and checklists an agent can follow. Put long detail in reference files beside it.
````

</details>

**What you should see after:** Your skill in `~/.claude/skills/<niche>-expert/`: a SKILL.md under 500 lines with reference files beside it. It shows you the skill's description and the files it made.

````text
description: Expert playbook, condensed from heyDominik, Brock Johnson and Kallaway, for growing a business or creator Instagram account with Reels that turn viewers into followers, leads and customers, covering niche, profile, ideas, hooks, scripts, trial Reels, metrics and DM/Story funnels. Use it whenever an agent plans, writes, critiques, diagnoses or measures Instagram Reels, profiles, Stories or Instagram lead funnels.

Files: SKILL.md (245 lines), 6 reference files (hooks and scripting, ideas and formats, algorithm and metrics, funnel and selling, production, case studies) and 3 expert notes files with video citations.
````

Took 7 minutes in my test.

## A real result

I ran all four prompts end to end for one niche, Instagram Reels growth. This is what came out.

**The three teachers it picked**

- [heyDominik (Dominik Rieger)](https://www.youtube.com/@heyDominik)
- [Brock Johnson (Build Your Tribe)](https://www.youtube.com/@BuildYourTribePodcast)
- [Kallaway](https://www.youtube.com/@kallawaymarketing)

**The skill folder it made**

````text
instagram-reels-growth-expert/
  SKILL.md                                  245 lines
  reference/hooks-and-scripting.md          178 lines
  reference/ideas-and-formats.md            157 lines
  reference/algorithm-metrics-trial-reels.md 148 lines
  reference/funnel-profile-selling.md       134 lines
  reference/production-and-workflow.md       85 lines
  reference/case-studies.md                  82 lines
  experts/heyDominik.md                     507 lines
  experts/BrockJohnson.md                   606 lines
  experts/Kallaway.md                       719 lines
````

**The first screen of its SKILL.md**

````text
---
name: instagram-reels-growth-expert
description: Expert playbook, condensed from heyDominik, Brock Johnson and Kallaway, for growing a business or creator Instagram account with Reels that turn viewers into followers, leads and customers, covering niche, profile, ideas, hooks, scripts, trial Reels, metrics and DM/Story funnels. Use it whenever an agent plans, writes, critiques, diagnoses or measures Instagram Reels, profiles, Stories or Instagram lead funnels.
---

# Instagram Reels Growth Expert

Condensed from three experts' research notes (video transcripts, 2025-2026):
- **heyDominik** (Dominik Rieger): 20 videos. Data from client accounts; business results first.
- **Brock Johnson** (Build Your Tribe): 8 of 20 videos (the rest couldn't be downloaded). Volume, format, Stories, DM automation.
- **Kallaway** (Kane Kallaway): 20 videos. Ideas, hook psychology, storytelling, view-to-buyer funnel.

Tags: **[D]** = heyDominik, **[B]** = Brock, **[K]** = Kallaway. Every number is the expert's own claim or estimate, not an Instagram figure. Platform details (caps, signals, features) change, so label them "as of the source" when you advise.

**Reference files (load when the task needs depth):**
- [reference/hooks-and-scripting.md](reference/hooks-and-scripting.md): every hook formula, lock-in zone, story loops, script structures, edit checks
- [reference/ideas-and-formats.md](reference/ideas-and-formats.md): outlier research, idea expansion, packaging angles, format lists, ready-made Reel recipes
- [reference/algorithm-metrics-trial-reels.md](reference/algorithm-metrics-trial-reels.md): how distribution works, benchmarks, retention-graph fixes, account diagnosis, the full trial Reels systems
- [reference/funnel-profile-selling.md](reference/funnel-profile-selling.md): strategy choice, profile setup, CTAs, DM automation, Stories, offers, money games
- [reference/production-and-workflow.md](reference/production-and-workflow.md): batching, filming, editing, AI, repurposing, scheduling
- [reference/case-studies.md](reference/case-studies.md): real examples with numbers, grouped by lesson
- Original notes by expert, with video citations: [experts/heyDominik.md](experts/heyDominik.md), [experts/BrockJohnson.md](experts/BrockJohnson.md), [experts/Kallaway.md](experts/Kallaway.md)

---

## 1. Core principles (what all three agree on)

1. **Customers matter more than views.** Views from people who will never buy are "empty calories" [K]. One Reel with 1.7M views brought 20 followers; one with 4,000 views brought $6,000 [D]. You need zero followers to make money, and Instagram doesn't pay you for followers [B]. Judge content by followers, leads and sales per 1,000 views.
2. **Start from the offer and the buyer.** Know what you sell and to whom, and build the content strategy from that [D][K]. Brand deals, low-ticket products, high-ticket services and physical products each need a different approach [D][K].
3. **Niche on WHO, stay broad on WHAT inside that "room".** A niche is a specific person plus the problems they have, not an industry ("fitness is an industry, not a niche") [B]. Cover many topics for that one person [D]. People follow you for one main reason [B]. Mixed topics give the algorithm mixed signals, so reach becomes random [D][K].
4. **The algorithm learns from who reacts.** It reads each Reel (speech, on-screen text, objects in frame, caption) and tests it on a small sample, mostly non-followers. Around 200 people per round, then 2K → 20K → 200K if they react well [K]. Each Reel is judged on its own, so a flop tells you little [D]. Serve the audience and the algorithm follows [B].
5. **Clarity first, then curiosity.** In the first ½-2 seconds the viewer must know what the video is about and who it's for, then have a question they want answered [D][K][B]. The visual is read before the words [B][K].
6. **Align every part of the hook.** The visual, on-screen text, spoken words (and first line of the caption) must tell the same story to the same person [D][K]. Kallaway says business owners get this wrong "every time".
7. **Retention decides reach.** Skip rate → holding viewers past ~5-10 seconds → watch time → shares. Likes push to followers; shares push to non-followers (Mosseri, cited by [D][B]). Curiosity drives retention, not camera quality or trending audio [B].
8. **Use data over gut, and borrow structure, not scripts.** Find outliers (a video doing ~5x the creator's usual views), take the topic and hook structure, and add your own opinion, experience and format [D][K][B]. Copying 80% of someone's Reel makes you a clone [K][D].
9. **Your own take must be original; the format doesn't have to be.** Proven topics and formats are fine. The insight, opinion and experience must be yours. AI-level, generic advice has no value [D][K][B].
10. **Repeat winning formats.** You'll get bored of a format long before your audience does [B][K]. Turn winners into series or "pillars" [D].
11. **Volume and consistency compound. Judge in batches, over months.** Quantity builds quality [B]. Post 30-50 Reels before judging anything [D]. Expect 6-12 months of steady work before real money [K]. Most people fail because they quit [B][K].
12. **Trust comes from a person, proof and experience.** People buy from people. Use a face for services and info products [K][B]. Show proof and real experience instead of credentials [K][B][D].
13. **Every Reel should lead somewhere.** Give a next step that fits the Reel's topic: a keyword comment that triggers a DM with a resource, a lead magnet, Stories or a binge-worthy profile [K][B][D]. Email or DM is where sales close.
````

[See the whole example on GitHub: the skill, experts.md, top3.md and the three research files](examples/instagram-reels-growth-expert/)

### Did it work?

Open Claude Code in any other folder and ask it something about your niche. It loads your skill before it answers. Here's what that looked like in my test:

````text
Q: I post 3 Reels a week for my dental clinic and get under 500 views. What should I change first?

Start with what your Reels are about and who they're for, not how often you post. Three a week is enough to grow, so volume isn't your problem. Most likely the content isn't aimed at one specific patient.

First, change how you measure success. A local clinic doesn't need 100,000 views. It needs people within driving distance who book. 500 views from your town can beat 50,000 from around the world. So count new-patient enquiries per Reel as well as views.
````

## If something breaks

The first ones are the exact errors from my test run. The rest are what people usually ask.

**`ERROR: Unable to download video subtitles for 'en': HTTP Error 429: Too Many Requests`**

YouTube is blocking caption downloads from your internet connection because they came too fast. Stop all downloads right away: retrying keeps the block going (mine lasted more than 3 hours). Let Claude write the research from the transcripts it already has, then ask it to fetch the missing videos a few hours later. A different network, like a phone hotspot, also gets around it.

**`API Error: 400 The following domains are not accessible to our user agent: ['reddit.com']`**

Claude Code can't read Reddit. It finds the experts through other sources instead. Nothing to do.

**`WARNING: [youtube] No supported JavaScript runtime could be found.`**

A warning, not an error: downloads still worked in my test. If downloads start failing, install deno (brew install deno on a Mac) and run the prompt again.

**`Deprecated Feature: Support for Python version 3.10 has been deprecated.`**

Your Python is old. It still worked. On a Mac, brew install yt-dlp gives you a version on a newer Python.

**`Sign in to confirm you're not a bot`**

YouTube wants yt-dlp to prove it's a person. Tell Claude Code: `use yt-dlp with --cookies-from-browser chrome` (or `safari`, or whichever browser you're signed in to YouTube with).

**A video has no English subtitles**

It gets skipped. That's fine: the other videos from that creator cover it.

**Prompt 3 is slow or hits your usage limit**

It reads about 60 transcripts with three sub-agents at once. Run it one creator at a time: add `Do only the first creator in top3.md.` to the end of the prompt, then run it again for the second and the third.

**Claude says it can't watch videos**

Right. It reads them instead: yt-dlp downloads each video's transcript and Claude reads every word of it. That's how the whole method works.

## Next

- Run it again for a second niche, in a new empty folder. Each run adds one more skill folder, and Claude Code picks the right one by its description, so they stack.
- To change a skill later, open Claude Code and ask it to edit that SKILL.md. It's a plain text file.

## License

MIT. Free to use and change.

Made by Christian Johnston (@christianjohnston.ai). Checked December 20, 2026.

Not affiliated with or endorsed by Anthropic or YouTube. Claude and Claude Code are products of Anthropic.
