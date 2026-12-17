# Remotion Production Guidance

Use this reference when Remotion is the editable assembly or revision system. The official Remotion skills contain the current implementation guidance; this file defines how that guidance fits the ZedBiz production workflow.

## Load The Right Official Guidance

- Read `remotion-best-practices` first when routing is uncertain.
- Read `remotion-create` when creating a new project or composition.
- Read `remotion-markup` for composition structure, animation, layout, typography, media, effects, audio, fonts, or timing.
- Read `remotion-captions` for captions and subtitles.
- Read `remotion-studio` for interactive preview work.
- Read `remotion-render` before rendering video or still output.
- Read `remotion-docs` before relying on an uncertain or changing Remotion API.
- Do not load every specialist skill when only one or two are relevant.

## Keep Tool Responsibilities Clear

- Video generators, avatar tools, stock libraries, owned footage, and screen recorders provide source scenes.
- `z-audio-production` provides the approved dry narration master and exact scene extracts.
- Remotion owns the editable multi-scene timeline, captions, titles, lower thirds, logos, calls to action, layout, timing, transitions, music, effects, and final render.
- FFmpeg prepares, trims, converts, mutes, extracts, repairs, and technically checks media.

## Assemble From The Approved Narration

- Set the composition timing from the approved narration rather than guessing scene duration first.
- Keep the full approved narration on the final timeline.
- Use scene extracts only to drive talking-avatar or lip-sync generation.
- When approved independent narration replaces generated speech, remove or mute that conflicting speech before final mixing. Preserve approved native dialogue when it is the chosen performance; do not replace or mute it merely because the clip enters Remotion.
- Keep music and effects on separate layers and below the narration.
- Add exact text and branding as editable Remotion layers, never as instructions for a generative video model.
- Treat each generated clip as a source bin, not a required full-length shot. Trim to the best frames, remove unstable starts and endings, and use multiple short shots inside one narrative scene when that creates better rhythm.
- Cut on purposeful movement when useful. Use cutaways, screenshots, graphics, reactions, or B-roll to cover weak generated frames and refresh attention without breaking the message.
- Establish the mood with the approved performance and score direction before polishing every effect. Add final sound effects and detailed audio punctuation after the picture cut is stable.

## Revise The Smallest Layer

- Change Remotion text, timing, layout, captions, music, or transitions without regenerating source video.
- Replace or regenerate only the scene whose visual content failed.
- Regenerate narration only when the approved script or performance changes.
- Preserve the previous approved render and editable project until the replacement is accepted.

## Proof And Delivery

- Check installed package versions and read the current official guidance for the feature being used. Use a bounded render worker count on a shared host. Follow [rendering and delivery recovery](render-delivery.md) for resource failures, audio joins and attachment-size limits.
- Render a low-cost proof before committing to a final client-facing export when the edit is complex or expensive.
- Review the beginning, every scene change, captions, audio synchronization, identity, exact text, and ending.
- Validate the final video and audio streams with FFmpeg or FFprobe.
- Use the approved proof resolution. A 720p draft may be the sensible low-cost choice for a current social test, but it is not an evergreen final-output rule.
- Save through z-files-folders into the owning assignment in Z1VC-Video-Creation-Files (Z-Operations shared drive). The editable Remotion project is working material; review exports are review material; approved versions are approved material.
- Render and inspect from local working storage when practical, then upload and verify the retained files in the assignment folder. Do not use a temporary local path as the final handoff location.
- Attach the playable MP4 through the conversation channel. A path, provider URL, or render log alone is not delivery.


