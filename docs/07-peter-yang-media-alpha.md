# 07 - Peter Yang media alpha: Behind the Craft mining

Mined Dec 28, 2026. Sources: the Kevin Ngo paid guest post (creatoreconomy.so, Dec 17 2026, read in full on the paid sub) plus Behind the Craft episodes #175, #160, #186, #146, #170, #108, #183 and #040. Full transcript repo: github.com/petergyang/behind-the-craft-transcripts.

Paywalled-content note: the Kevin Ngo post's own prose stays private; this doc paraphrases the methods and links only public artifacts (his repos, demos, the public half of the post).

## 1. Kevin Ngo: one person, three formats

- **Last Lantern** (2D tower defense browser game). Kickoff prompt with 5 parts: overview, the look, world and cast, how it plays, sound. The full 1,400-word prompt is public: github.com/kevintngo/last-lantern (PROMPT.md). He generates concept art FIRST and feeds the same concept art into every asset request so the style never drifts. Maps: Claude plans road and tower spots in code, draws a flat-colored sketch, an image model paints the detailed map, then SAM segments the painted road/spots so gameplay anchors land in the right places. Characters animate in 8-frame walk cycles on transparent backgrounds; a Claude script aligns every frame by the feet. Sound is ElevenLabs (sfx from one-line descriptions, music from style + scene + instruments + tempo + loopable, instrumental); a script evens out volume. Last step: playtest with real people and fix by name ("map too yellow").
- **Still here** (48-second illustrated film, every frame drawn in JS by the model). One structured prompt: role (world's greatest animator/director), look (dry art tools, colored pencil on clean paper), format (every frame as JS, 24fps, 40-50s), story, drawings (loose but recognizable), feeling (human-drawn emotion), music (API key in .env.local, analyze the track and sync animation to it), and subagents all on the same model.
- **Voidlight** (3D action game built from 73 generated models). Start from one adapted prompt (he themed @loktar00's dungeon prompt into a space opera), one HTML file, self-playing until you take over. Every image prompt is a short object description PLUS A SHARED STYLE PARAGRAPH (isolated object photographed like a scanned film-VFX asset on a plain mid-grey studio background, soft shadowless light, one line of world lore). All 73 images look like one world. Image-to-3D via Tripo3D H3.5, detailed shape + highest texture quality, about 9 minutes per model. Characters: a 4-view turnaround image ("full-body character turnaround reference, seen from the left/right/behind/front, unchanged in every detail, same pose, no text or logos") into Tripo3D multiview, then Blender scripting plus mocap. Claude places, lights and scripts the final assembly.

Alpha to steal: the shared style paragraph is the consistency trick; code-generated assets come first and image assets only where code cannot go; animate 8 frames at a time with a feet-alignment script; iterate against real playtesters.

## 2. Peter's own video-in-code playbook (#175)

Seven videos made in code with Sonnet/Opus 5.5: memes, animated graphics, launch videos, vertical shorts, talking-head edits, an animated music video, a near-anime clip.

- Prompt shapes that worked: "Make a dynamic 20-second video with animated graphics that shows X. Give it your all and be extremely creative." And style-copying: paste the link to a video you love, then "make a video in that style with my story."
- Hyperframes (free, on GitHub) for anything brand-shaped: give it your fonts, colors and logos up front; it shows keyframes before rendering so you give feedback mid-build instead of after.
- The feedback loop: voice-dictate notes; tell the model it has good taste and to be creative (he swears the flattery changes output); ask for three music options and pick one; the model syncs animation to the track itself.
- Music: Suno advanced mode, style prompt plus lyrics, download, hand the track to the model to sync and to pick the best moments.
- Anime-grade shots need a real video model: Kling through fal.ai with about $15 of credits. Everything else is plain code.
- Vertical shorts: "bright modern vertical short for <site>, evaluate the production with sound" - promo plus CTA copy in one shot.
- Talking-head edits: raw footage in, "make it like a professional editing studio," expect several iterations.
- Token-efficient enough to run on the $20 plan.

## 3. Riley Brown (#160): content at scale with agent skills

- Make what gives you energy; package after. Film the hook LAST, from the best moments of the take; AI reads the transcript, scrapes YouTube for a proven intro format, and pours your topic into it.
- Hook acronym BRENS: Big, Relatable, Easy, New, Safe. Safe matters most on long videos: reassure viewers their time is protected (name the guest's credibility, promise payoff by the end).
- Hook-outline skill: condense any high-performing video into intro plus outline, then convert your own ideas into that structure.
- YouTube-researcher skill on the Supadata API: full transcripts in one call; scrape a whole channel with sub-agents in about 30 seconds. GPT models refuse to quote transcripts; Claude and open models do not.
- His skill shelf: hook outline, thumbnail designer, Excalidraw diagrams, Remotion best practices (motion graphics), Typefully (draft tweets all week, fire them Monday), internet image puller (SerpAPI).
- Skill creation loop: never design skills up front. Do the work manually once, tell the agent "turn this into a skill," then TEST IN A FRESH CHAT and correct by outcome ("you didn't do X, change the skill so it doesn't happen again"). Never hand-edit skill files; models change.
- Thumbnails: scrape proven thumbnails onto a board (Paper, AI-native Figma), replace the face with image editing, iterate in plain language, and style-match by pasting two references and saying "make it look like these."
- The moat is quality over batching: agents make research cheap, so put MORE research into each video. Batching reads as soulless.
- Business layer: sponsorships and mid-rolls are the sure path; shipping a SaaS is the hard one.

## 4. Peter's pipeline automation (#170)

- List EVERY manual step first (research, interview guide, recording, transcript, title and thumbnails, newsletter, clips, social posts), then ask the model which steps it can own.
- One skill per phase, plus an orchestrator skill that walks the phases in order.
- Research gate before committing: scan the niche's best-performing videos; if nothing in the niche performs, do not make the piece.
- Record locally (Riverside), then drive packaging through its MCP.

## 5. Editing vocabulary (#186, #146)

- Hyperframes is HTML-native, which is why agents are good at it. Ask in editor vocabulary - rough cut, parasite words (filler), pauses, retakes - and you get one-shot results and spend fewer tokens.
- Free TTS via a local model skill (downloads on demand); HeyGen and ElevenLabs connect as paid options.
- Jake Moran edited video for six months before becoming the person Peter calls the leading expert on AI editing: editing skill is prompting vocabulary now, not timeline craft.

## 6. Shorts editing, nearly free (#183)

- A /video-short skill takes a raw recording to a finished short: it proposes a scene-by-scene plan, sources B-roll with reviewable links, adds VEO clips, Lyria music and Nano Banana graphics. Everything is free except the Gemini API key, which costs cents.
- Key safety rule: never paste API keys into the agent chat; have the agent open the .env file and paste there.

## 7. Game builds (#108)

Spec first with three playable milestones, links to the art assets, and ask-user-question so the model co-writes the spec. Free asset packs from itch.io and opengameart; bypass-permissions mode for fun builds keeps the loop fast.

## 8. Writing prompts (#040)

Five prompts, all example-grounded: transcript takeaways (paste a transcript, get section summaries plus quotes), transcript to written interview (paste 10-15 minutes at a time so nothing gets cut), thumbnail/title brainstorm (10 variations grounded in proven examples), social posts for X and LinkedIn, and a newsletter draft. Meta-principle: the prompts work because they embed examples from his best manual work, not because of clever wording.

## 9. Steal-first list for this repo's stack

1. Shared style paragraph (Kevin Ngo) into the media-generation pipeline: highest-leverage consistency trick.
2. Hyperframes into Claude Code: free launch-video and shorts engine, and its keyframe loop mirrors our playtest loop.
3. BRENS plus film-the-hook-last into the 30-day plan: applies to the very next script.
4. One skill per phase plus a research gate: the pattern for automating content ops; the Notion Hub tasks db already fits the orchestrator skill.
5. Tripo3D image-to-3D plus 4-view turnarounds: the path to a real 3D avatar game character (the avatar-arena build's next step).
6. Suno and fal.ai/Kling only when code cannot do it: free tier first, spend where quality demands.
