---
name: z-video-production
description: "Create, edit, assemble, validate, revise, or deliver videos with the lightest reliable workflow. Use for production, not independent creative critique."
---

# Z Video Production

Make the requested video without adding process the job does not need. Treat this skill as a decision framework, not a fixed production sequence.

Use this skill for video planning, generation, editing, assembly, revision, technical inspection, or delivery. Do not use it for an independent creative-quality verdict, a successful-video breakdown, or a reference comparison. Route those requests to `z-video-critique` when it is available. Do not use this skill for standalone audio, still images, logos, or publishing unless that work is part of the video assignment.

When an approved topic or offer still needs a focused hook, short spoken script, performance direction, or visual beats, use `z-video-creative-direction` first when it is available. Creative direction decides what the video should say, feel like, and show; production decides how to make it with the available tools.

## Choose The Lightest Reliable Route

- Start from the user's actual outcome, source material, constraints, and definition of done. Clarify only missing information that would materially change the result.
- Choose the simplest suitable combination of generation, recording, stock or owned media, editing, assembly, and inspection.
- Use the user's requested product or provider when feasible. Otherwise choose from tools that are genuinely available in the current runtime.
- Before paid generation, verify the callable route, required inputs, current limits, and material estimated cost. Inspect the live model schema when the provider exposes or requires one. Do not confuse documented capability with a working connection.
- Before declaring a model unavailable, check the relevant connected providers' live video catalogs. A static inventory or general model list is not exhaustive. Resolve the exact requested version; do not apply another version's limits. Use [provider discovery and generation guidance](references/provider-generation.md) for model selection, references, native dialogue, costs, continuation, or recovery.
- Preserve a one-generation request when supported. One generation may include several camera cuts; it does not mean one unbroken shot. Do not add separate narration, lip-sync, or assembly unless the result needs it.
- For paid work, quote the complete requested deliverable and check the available balance: all clips, reference inputs, voice work, lip-sync and required finishing. Keep estimated, charged, refunded and unverified costs distinct; report generated-minute and finished-minute rates separately when requested. Existing approval applies within its scope and total ceiling.
- A quick clip may need only generation, a sensible review, and delivery. Add planning, records, proofs, editable sources, or a companion critique only when their value justifies the effort.
- For a 15–30 second attention reel, prefer the Level One creative packet: one hard hook, one useful trust point, one call to action, a short performance map, and a few visual beats. Do not turn a fast reel into a long treatment or force several lessons into it.

## Route Analysis And Independent Critique

- Use `z-video-analysis` when the assignment requires understanding a reference video, tutorial, demonstration, or screen recording and extracting information, actions, claims, or timestamped evidence. Do this before the dependent production decision. Do not add an analysis pass to every render by default.
- Use `z-video-critique` for creative-quality judgments, readiness reviews, successful-video breakdowns, and creative comparisons. When both information analysis and creative judgment are needed, pass the source, findings, and inspection limits from analysis to critique; analysis alone is not a creative verdict.
- Read [video-critique handoff guidance](references/video-critique-handoff.md) for review ownership, scoped checkpoints, the review packet, and correction rechecks. A reviewer may read this production skill for context without becoming authorized to edit, generate, spend, or publish.
- Verify the needed companion is available in the active runtime. If analysis is unavailable, state the missing route and provide only findings supported by the available tools; stop dependent decisions when the missing evidence could change them. Follow the required-critique stop rule below when critique is unavailable.
- Report the exact media version, coverage, methods, and unchecked areas. Skill installation, a transcript, selected frames, or a successful decode does not prove complete visual-and-audio inspection.

## Deliver The Requested Media Type

- If the user requests a video or video clip, completion requires a playable video file. An image, audio file, production plan, provider link, or promise to check later is not a substitute.
- Save completed provider media into the owning assignment in Z1VC-Video-Creation-Files (Z-Operations shared drive) through the z-files-folders skill before reporting success. Return the actual playable file through the channel's supported media attachment route; treat a URL as backup access only.
- If the requested media cannot be produced, report the real job status and failure. Do not disguise a fallback asset as the requested deliverable.
- For delayed jobs, keep the real job reference, use the runtime's supported background or status-check route, and check provider history before retrying. Do not abandon the job or submit a duplicate merely because generation is slow.

## Store Every Retained Asset In Z1VC-Video-Creation-Files

- Production files live in Z1VC-Video-Creation-Files in the Z-Operations shared drive. The only retained copy belongs there, not in a personal My Drive, a provider account, a chat thread, or a temporary VPS folder.
- The z-files-folders skill decides the destination, folder names, filenames, duplicate handling and verification. This skill only decides which files to save and when. Hand it four things for every save: the owner (venture, client or business function), the existing assignment folder if any, each file's purpose, and its production status.
- Find the correct owner folder first. Owners can sit under a category group, for example Z1VC-Core-Ventures-Video-Creation > ZCRT-Resort-Tourism > ZCRT-Paradise-Fishing, or Z1VC-Core-Ventures-Video-Creation > ZCLV-LightningIM > ZCLV-Assignments. Use the existing assignment folder when one exists. Create one only for a new assignment, named by the ZedBiz Files & Folders Guide convention; never force a date pattern.
- What to save and when:
  - When a job completes: source takes, generated clips, B-roll, presenter clips, images and brand inputs (source or working material).
  - When an edit changes: the editable assembly project, captions and its project assets (working material).
  - When a draft is ready for review: the playable review export (review material).
  - When approved: the approved master and delivery export (approved material).
  - Always: production records, meaning instructions, prompts, settings, job references, costs, filenames, hashes, approval status and links (record material).
- Inside an assignment the standard folders are Source-Files/, Working-Files/ (with Audio/, Visuals/, Assembly/ and Captions/ as needed), Review-Files/, Approved-Files/ and Assignment-Records/. Do not create empty folders.
- Business records stay with the venture, client or business function. Assignment management stays in Asana. Existing documents are linked or shortcut, not copied.
- Local agent or VPS storage is temporary working space. Render and inspect locally when practical, then save retained inputs, editable sources, review exports and final files through z-files-folders and verify them there.
- Stop if the owner, permissions or destination are unclear.

## Close Out Local Working Files

- Use a dedicated scratch folder for each job and keep a list of the files you create for temporary use.
- At closeout, open the retained deliverables and any editable sources, inputs and evidence needed for revision from the assignment folder in Z1VC-Video-Creation-Files. Check that review, revision and handoff work has finished.
- Remove only this job’s verified disposable downloads, extracted frames and test renders from its scratch folder. Keep unique files, active review files and anything with an uncertain owner or retained copy. Leave shared folders, backups and application-managed storage alone.
- Report what was cleared and what remains for follow-up. If a retained copy cannot be verified, keep the local file.

## Use Audio First When Timing Or Voice Matters

- Choose the audio method before spending: native dialogue for an appropriate one-off scene; approved independent narration for exact repeatable voices, controlled wording, or lip-sync work. If a character will recur, establish and save the approved appearance, voice route, settings and sample takes first. A native generated voice is not automatically a reusable voice ID.
- Lock the spoken script before producing narration, lip-sync, captions, or final scene timing.
- Use `z-audio-production` to create the full approved dry narration when voice identity, exact wording, performance, or repeatability matters.
- Treat that full narration master as the final timing and performance source. Cut exact scene extracts from it; do not generate unrelated scene narrations that can drift or overlap.
- Give a talking-avatar or lip-sync route the exact scene extract when it requires audio. B-roll does not need to speak.
- Preserve approved native dialogue and its timing. Only remove or mute generated speech when replacing it with approved independent narration. Do not get stuck forcing a provider to return a silent clip when muting unwanted audio during assembly solves the problem.

## Use Remotion And FFmpeg Deliberately

- Use Remotion for multi-scene editable assembly, captions, titles, lower thirds, logos, offers, URLs, calls to action, layout, timing, transitions, and repeatable revisions.
- Before changing a Remotion project, read `remotion-best-practices`, then load only the relevant official Remotion skill such as `remotion-markup`, `remotion-captions`, or `remotion-render`.
- Use FFmpeg for practical media preparation and inspection such as extracting or muting audio, trimming, conversion, concatenation when simple, frame capture, and final stream validation.
- Treat generated video as source material rather than a finished branded edit when exact text, consistent captions, multiple scenes, or future revisions matter.
- Read [Remotion production guidance](references/remotion-production.md) for an audio-led multi-scene edit or material Remotion revision.
- Before using a new feature, check the installed Remotion packages and actual FFmpeg binary/build capabilities. Use [rendering and delivery recovery](references/render-delivery.md) for constrained rendering, audio joins, file-size limits and final-export checks. Software upgrades require the applicable authorization; a production request alone is not a fleet-upgrade instruction.

## Treat Generated Clips As Source Material

- Distinguish a scene from a shot. One scene may contain several short shots, crops, inserts, or cutaways.
- A provider's 8–12 second output does not have to remain an 8–12 second final shot. Keep only the strongest usable moments; a final edit may use 1–3 seconds from a longer generation.
- Trim unstable openings, broken hands or faces, dead holds, weak endings, unwanted text, and model drift. Cut on useful motion when it improves flow.
- Use a relevant cutaway, screenshot, graphic, reaction, or B-roll beat to hide a weak visual moment or refresh attention. Do not use B-roll as random decoration.
- When correcting generated motion, change one important variable at a time so the producer can tell what solved or worsened the result.
- Keep generation prompts concise: the action or story beat, the camera behavior, and the intended emotion. Add more detail only when it controls a known failure.

## Preserve What Should Not Change

- Keep approved audio or visual assets stable when changing an unrelated layer. Do not silently change an approved script, timing, voice, identity, offer, call to action, brand treatment, provider, duration, aspect ratio, or delivery format. Revise the smallest part that solves the problem.
- Treat a supplied or approved script as the spoken words unless the user authorizes an adaptation.
- Never overwrite the only original or approved master. Save a new version when rollback may matter.
- Use an available audio-production skill—prefer `z-audio-production` when it is installed and authoritative—if consistent, approved, reusable, cloned, or lip-sync-critical audio matters. Do not force a full audio workflow onto casual audio that does not need it.
- When approved narration exists, use it as the timing source and final narration track. Derive scene audio from that master, mute conflicting audio embedded in generated avatar clips, and do not regenerate the same line merely to change a visual.
- When exact captions, logos, prices, calls to action, URLs, or other critical text matter, add them with an editable composition or editing tool rather than trusting generated pixels.
- Use character references or saved identities when the same identifiable person must remain consistent. Do not require a character package for disposable or unrelated people.
- Save editable sources and useful job details when revisions, reuse, handoff, rights, or accountability are reasonably expected.

## Scale Up Only When The Job Earns It

- Use more structure when the production is expensive, complex, repeatable, identity-sensitive, rights-sensitive, client-facing, revision-prone, or split across people or agents.
- Possible controls include a brief, shot list, approved audio, identity references, provider or rights records, proof render, editable project, companion creative critique, or completion evidence. Use only the controls that reduce a real risk or future cost.
- Read [Advanced production guidance](references/advanced-production.md) when meaningful spend, recurring identity or voice, uncertain rights, client or public delivery, multi-worker handoff, or likely revisions create material risk.
- For every new or meaningfully edited Structured or Managed video, hand off the first complete playable **Review Draft** to `z-video-critique` when it is available. Use the shared packet, separate-review route, and revision rules in [video-critique handoff guidance](references/video-critique-handoff.md).
- A disposable clip may use a basic production review when an independent critique would add no practical value. A critique request by itself does not authorize production changes.
- If the companion is unavailable, record: **Basic video review completed; ZedBiz video critique companion unavailable.** Do not treat this fallback as sufficient for work that explicitly requires full critique or is costly, high-risk, client-facing, or publication-ready.

## Respect Authorization Boundaries

- Obtain approval before meaningful paid generation when the user has not already authorized the spend.
- Do not publish, launch an ad, or deliver client-facing media unless that external action is authorized.
- Confirm permission and suitable usage rights before cloning or imitating a real person or using third-party media. Possessing a local file does not prove commercial usage rights.
- Check provider job history and real status before retrying or abandoning a slow or timed-out paid request. Do not repeatedly spend against the same failure; after two failed paid attempts for the same asset, stop and report unless further spend is authorized.
- Never invent provider output, job IDs, a completed render, or an inspection result. Do not silently substitute a materially different provider, model, voice, identity, or format to bypass a failure.
- A critique verdict is not approval, client delivery, publication authority, or proof that untested rights, platform, accessibility, or technical requirements pass. Only the authorized approver can approve those actions.

## Finish Against The Request

- Inspect the actual completed render across its full timeline using playback, video analysis, or an equivalent visual-and-audio review. Metadata-only inspection does not prove the video is good.
- For dialogue, check actual spoken words, speaker assignment, voice and appearance continuity, complete ending, natural pauses and sound across cuts. Record sampled analysis coverage; do not claim precise lip-sync verification from metadata, still frames or sampled model review alone.
- Confirm it opens, plays, satisfies the requested content and format, and has no obvious visual, audio, timing, freeze, corruption, or truncation failure. Check delivery-specific details such as duration, aspect ratio, caption accuracy and synchronization, identity, brand treatment, text readability, safe areas, or platform compatibility when they matter.
- Treat a production review as a safeguard, not a substitute for the independent creative verdict where the companion critique is required. After a critique finding, apply only the stated correction, render a new complete playable version, and return it for targeted recheck. Do not reopen settled preferences or mark unresolved work ready because a normal correction limit is reached.
- Run the production technical inspection on the exact final export after creative review. Rendering, compression, cropping, caption generation, and final audio mixing can introduce failures that were absent from the Review Draft.
- Report and attach the actual output file when the channel supports attachments, whether it is a Working Draft, Review Draft, proposed Approved Master, or approved final, meaningful cost, and any unresolved limitation. Include the saved project location, provider, model, and job ID when they materially help recovery or accountability. A delivery attempt without a playable file or confirmed attachment is not complete.
- Do not create a manifest or formal completion report unless it helps this particular job or the user requests it.
- Use the lowest output resolution that is approved and adequate for the current proof, platform, and audience. Do not hard-code 720p or 1080p as a permanent rule; the controlling brief decides. Re-render at a higher resolution only when the expected use or visible quality justifies the extra cost.
