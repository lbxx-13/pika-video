English · [简体中文](README.zh-CN.md)

# Pika Video

Edit existing footage into clear, finished videos with an AI agent. Pika Video adapts to the editing software and tools already available in your project. It can help plan a cut, refine pacing, captions and audio, create aspect-ratio versions, review an existing edit, and verify exports.

[Visit Pika Video](https://pika-video.mytools.fyi/)

## What it can help with

| Use case | Typical work |
| --- | --- |
| Social and short-form video | Establish the hook, remove repetition, shape pacing, and reframe for the target platform |
| Interviews, podcasts, and talking heads | Organize sections, tighten pauses, preserve meaning, and improve dialogue and captions |
| Tutorials, screen recordings, and demos | Follow the task sequence, remove waits, and keep important UI visible and readable |
| Promos, explainers, and event recaps | Plan story beats, order shots, place music, and shape the ending |
| Multi-format delivery | Create landscape, square, and vertical versions and check every crop |
| Edit review | Inspect pacing, continuity, dialogue, captions, framing, and export settings; provide notes without editing when requested |

What can be executed depends on the project and installed editing tools. The skill inspects the environment instead of assuming a specific editor or command is available.

## Install

Run in a terminal with Node.js and npm available:

```bash
npx skills add lbxx-13/pika-video --skill pika-video -g
```

The installer prompts you to choose an agent. You can also select agents explicitly with `-a`:

```bash
npx skills add lbxx-13/pika-video --skill pika-video -g -a codex -a claude-code
```

To remove the skill, use the installer's remove command and select `pika-video`. Installation scope and supported agent names depend on the current installer prompt.

## Get started

Place the footage in the project or attach it to your agent, then describe the result you want. Include the platform, length, aspect ratio, language, tone, must-keep moments, and deliverables when you know them. The agent will inspect the project, use sensible defaults for non-critical details, and ask only when missing information would materially change the edit.

### Make a short social video

```text
Use Pika Video to turn the footage in this project into a 45-second vertical social video. Establish the subject quickly, keep the original media intact, and add accurate English captions. Export a review copy first; wait for my feedback before making the final version.
```

### Tighten an interview

```text
Tighten this interview by removing long pauses and repeated points while preserving the speaker's meaning and necessary context. Add readable captions and keep the editable project and caption file.
```

### Edit a tutorial or demo

```text
Turn this screen recording into a tutorial under two minutes. Keep the steps in order, remove waiting time, make important buttons and results easy to see, and keep captions away from key interface elements.
```

### Create another aspect ratio

```text
Make a 9:16 vertical version of the existing landscape edit. Reframe around the person and essential text, and show me a crop preview before exporting the final version. Do not stretch the image.
```

### Review without editing

```text
Review this cut for story, pacing, dialogue clarity, caption sync, framing, and ending. Give me prioritized notes and suggested fixes. Do not modify the project or export a video.
```

### Plan before editing

```text
I want to make a product introduction from these clips. Inspect the footage and give me a timecoded outline with shot suggestions first. Wait for my approval before editing.
```

## Workflow

1. Confirm the audience, purpose, length, platform, aspect ratio, language, and deliverables.
2. Inspect the footage and existing project; note usable moments, dialogue, audio, and constraints.
3. Choose the right depth: make a small direct edit, provide review notes only, or draft a timecoded outline for a larger edit.
4. Edit in the existing project or a separate working copy; preserve the source media.
5. Render a review version and refine timing, captions, framing, and audio against the brief and feedback.
6. Check the actual exported file, then deliver the final video and editable project where available.

## Repository layout

```text
pika-video/
├── SKILL.md                          # Skill entry point and shared workflow
├── agents/openai.yaml                # Display information for compatible agents
├── references/editing-workflow.md    # Planning, editing, iteration, and review
├── references/editing-playbooks.md   # Strategies for common video types
├── references/captions-and-audio.md  # Captions, dialogue, music, and effects
├── references/export-and-delivery.md # Aspect ratios, encoding, and delivery checks
├── README.md                         # English documentation
└── README.zh-CN.md                   # Simplified Chinese documentation
```

The entry point stays focused on shared rules. Agents load the relevant guide for the task instead of reading every reference up front.

## Media and file handling

- Keep original footage intact and work in the existing project or a clearly named copy.
- If asked for review only, give recommendations without changing project files.
- Do not upload, publish, or send a video to an external service unless explicitly requested.
- Use supplied, project-owned, or clearly licensed media.
- Base captions on original dialogue or an approved transcript; flag uncertain transcription for review.

## Guides

- [Editing workflow](references/editing-workflow.md): inspect assets, choose a path, shape a story, iterate, and review
- [Editing playbooks](references/editing-playbooks.md): social clips, interviews, tutorials, promos, recaps, and format versions
- [Captions and audio](references/captions-and-audio.md): transcripts, captions, dialogue, music, and sound effects
- [Export and delivery](references/export-and-delivery.md): aspect ratios, encoding, multiple versions, and file checks

## Support and contributions

For an editor, format, or workflow issue, open an Issue with reproduction steps, environment details, and the expected result. Remove personal information and confirm media can be shared before attaching any samples.
