# Editing workflow

Use the parts that fit the edit. A small trim does not need a full production plan; a multi-clip story or campaign video benefits from a short timeline outline before implementation. Load [Editing playbooks](editing-playbooks.md) when the content type calls for a specialized approach.

## 1. Understand the brief and assets

Identify the intended viewer, purpose, target duration, destination platform, aspect ratio, language, tone, and delivery path from the user's request and project. Inspect the footage and existing edit before proposing changes. Note useful takes, dialogue, existing music, and any constraints already encoded in the project.

Separate fixed requirements from preferences. Fixed requirements include must-keep facts, legal copy, duration caps, brand assets, and required format. Preferences include pacing, transition style, and music mood. Do not let a stylistic preference undermine clarity or a fixed requirement.

Ask only for missing information that would materially change the edit. Otherwise state a reasonable default. Do not infer permission to publish, upload, or overwrite originals from a request to edit.

## 2. Choose the editing path

- Continue an existing NLE or video project when it already contains the media, timeline, graphics, or required workflow.
- Use a command-line media tool for straightforward trims, joins, track replacement, subtitle muxing, resizing, or format conversion.
- Use a programmable composition system for repeatable graphics, data-driven edits, or precise animated sequences when it fits the project.
- Keep the edit portable when practical: preserve the editable project and record any dependencies or fonts that are necessary to reopen it.

Do not switch tools just to match a preferred stack. Inspect available commands and project scripts before choosing flags or render settings.

If there are several reasonable paths, give a short recommendation and tradeoff before making a disruptive project migration. Do not install an editor or download large media dependencies without a clear need.

## 3. Shape the cut

For larger edits, write a concise sequence plan before assembling: opening hook, key beats, transitions, close, estimated timing, and audio/caption needs. Keep the sequence driven by what the footage actually shows. Prefer clear cuts and motivated transitions over effects that obscure the subject.

Use a lightweight timecoded outline when helpful:

| Time | Picture / source | Spoken content or text | Edit intent |
| --- | --- | --- | --- |
| 00:00–00:04 | Source clip and in-point | Hook or key visual | Establish why to keep watching |

Mark source names and approximate in/out points when they are available. Mark unknown timing as approximate rather than inventing precision. Keep the outline short enough to review quickly.

For short clips, establish the subject or promise early. Remove dead air and repeated information without making speech feel unnaturally rushed. Let important reactions, demonstrations, and title cards remain on screen long enough to understand.

For multiple aspect ratios, reframe each version around the subject and important on-screen text. Do not simply stretch, crop, or shrink a wide edit without checking the result.

## 4. Implement and refine

Work in a copy or the existing editable project. Keep source filenames and media untouched. Render a review copy after the main structure is in place; use feedback or visible playback to refine timing, transitions, captions, and audio balance.

Avoid adding stock footage, music, effects, or claims that were not requested or supported by available assets. Preserve the user's chosen visual style and existing brand assets.

When feedback arrives, map each requested change to a specific time or section, apply those changes, and check nearby cuts for continuity. If feedback conflicts with a hard requirement or would materially change the story, explain the conflict and propose a resolution.

## 5. Verify and hand off

Inspect the export at the intended size and listen to the whole piece or representative sections, including its start and ending. Check dialogue sync, abrupt audio cuts, captions, black frames, and any crop-sensitive text. Verify the file's duration, frame size, frame rate, audio stream, and container with the project's available media tools.

Return the review copy or final export at a clear path. Include the editable project when available, state which version is final, and briefly note any unverified or blocked part.

## Review checklist

Prioritize issues that block understanding or delivery. Check:

- **Story:** Is the subject or promise clear early? Does each section advance the point? Does the ending feel intentional?
- **Pacing:** Are pauses and repetitions purposeful? Do key reactions, demonstrations, and titles stay visible long enough?
- **Continuity:** Are cuts, screen states, gestures, and room tone coherent? Are there accidental black or frozen frames?
- **Picture:** Is the subject visible? Are important UI elements, titles, and faces inside the safe area for each version?
- **Audio:** Is speech intelligible? Are levels steady? Are there clipped words, unwanted gaps, abrupt endings, or sync drift?
- **Captions:** Are wording, speaker labels, line breaks, timing, and placement correct and readable?
- **Delivery:** Does each requested export open and match its intended duration, dimensions, frame rate, and stream requirements?

For a review-only request, deliver prioritized findings and timecodes without editing files.
