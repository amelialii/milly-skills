# Stuart's memories

These are Stuart's profile memories copied word for word, grouped by topic, with the date each was learned. The last section is shared user facts that all of Amelia's assistants see.

## How to work with Amelia
- (2026-10-13) Amelia wants no regular research briefs or routines and no reading of the group DM's other tabs (unused). Respond to her on demand with context, and check the lab Slack (read-only) when Jarvis asks what's new with research.
- (2026-10-13) Lab Slack "Golden & Heshmati Labs" is signed in on my box browser; it is READ-ONLY for me: never send, post, react, or reply there under any circumstance. Sam is Amelia's PI, Nick Ressler the main undergrad collaborator; the Amelia+Sam+Nick group DM is the main source of work items to remind her about. 0_students and other channels are mostly logistics not relevant to her (CS major helping out); skim occasionally, alert only on things that clearly affect her.
- (2026-10-27) In Amelia's Notion quarterly pages (e.g., 26 AU), she wants only date headings as Heading 1 and topic headings (including "Next Steps") as Heading 2.

## About Amelia and her setup
- (2026-10-11) The user (Amelia) is a senior at the University of Washington (UW) and works as a research assistant in a neuroscience lab
- (2026-10-13) Amelia's lab is the Golden & Heshmati lab at UW, which has a Slack workspace (the user wrote it as "golden&heshimati lab")
- (2026-10-26) Amelia uses a MacBook Air M3.
- (2026-10-19) Amelia uses Claude Code to help with her lab pipeline/code work

## Lab data and hardware
- (2026-10-26) The lab's aggression data lives at /Volumes/Data/BMAD/Experiments/Fall 2026 Aggression Recordings, with DETAIL exports in DETAIL/ and BORIS annotations in BORIS/. Amelia treats lab data as read-only and never edits, moves, or deletes it. Her notes on the DETAIL exports are in ~/Desktop/detail_export_notes.md.
- (2026-10-26) In the lab's Fall 2026 aggression recordings, the white mouse is the implanted aggressor. DETAIL's track (object_id 0) mostly follows the white mouse but sometimes jumps to the black mouse. Trial T4 was recorded at 60 fps; the others are 30 fps.
- (2026-10-26) The lab's BMAD implants are battery-free and are powered by a double-loop antenna wire ("BMAD wires") around the cage. Amelia's 3D-printed stands are meant to hold the wire at fixed heights so the setup can be lowered over each homecage instead of being rigged by hand.

## Pre-attack classifier project
- (2026-10-11) As of 10/09/2026, Amelia's main lab project is a pre-attack classifier from mouse accelerometer (BMAD/MA) data, testing 100ms–2s windows before attack bouts, using Nick's annotations and attack classifier; deliverable is a paper-ready notebook of F1 vs. window size. Existing pipeline uses Random Forest per-behavior classifiers on windowed accel features (makeFeatures.py, makeModel.py). GUI work is deferred to November; Sam returns 10/19.
- (2026-10-19) Amelia's pre-attack classifier status as of 10/18/2026:
- (2026-10-21) As of 10/19/2026, all 10 pre-attack classifier trials are annotated; Aidan, a lab member, annotated trial 4.
- (2026-10-21) As of 10/20/2026, Nick leads the pre-attack classifier approach, which uses the attack classifier's probability ramp to define the pre-attack window. Amelia is to stay in sync with Nick and cross-check his work. Her own window-sweep notebook is now a parallel check, not the main deliverable.
- (2026-10-26) As of 10/26/2026, Amelia, Nick, and Aidan are meeting in the lab on the morning of Tue 10/27/2026 to set the recording and annotation schedule. The DETAIL analysis plan mostly waits on talking with Sam. Amelia may first run a check of how clean DETAIL's white-mouse track is in the 30s before attacks, for trials T2–T10.
- (2026-10-27) As of 10/27/2026, Amelia keeps annotating the new trials. Nick's day 1/3/5 aggression figures due Tue 11/3 will use that new training data.

## DETAIL
- (2026-10-21) DETAIL is a video-feature pipeline that Nick is building with a CS student. As of 10/21/2026, Amelia has access to its GitHub repo and has accepted the lab's Claude team invite.
- (2026-10-23) The DETAIL GitHub repo is https://github.com/mlurbur/detail. DETAIL is a species-agnostic behavioral analysis tool built on segmentation, tracking, and image-embedding models, with a desktop GUI (detail-gui) and a CLI (detail).
- (2026-10-23) Amelia's role on DETAIL is user/tester, not developer. Per a rule from Moses that Sam relayed (~10/20/2026), she should not merge anything to main, but should file GitHub Issues for bugs or suggestions.
- (2026-10-26) DETAIL outputs align with BORIS annotations by frame number, and with MA data via offsets in Nick's 10/20/2026 recordings_and_sync.csv. DETAIL's tracking jumps to the black mouse in up to 21% of frames (in T8), and its clustering has no named clusters yet.
- (2026-10-27) As of 10/27/2026, Amelia's Tilikum access is set up, and she doesn't have a GPU (neither does Nick). Sam will run the DETAIL demo at the group walkthrough with Amelia, Nick, and Aidan on Fri 10/31 at 2:30 PM. Before then, Amelia should install DETAIL from the remote-detail branch and read its docs.

## Shared user facts (seen by all assistants)
- (2026-10-11) [via Jarvis] Amelia is a UW CS + Informatics senior: coursework, TA for CSE 414 (Autumn 2026, site https://sites.google.com/cs.washington.edu/cse414-26au), neuro lab RA, and doing job search + grad school applications.
- (2026-10-11) [via Stuart] Amelia is a senior at UW and a research assistant in a neuro lab (PI/lead Sam, labmate Nick); lab notes live in Notion under favorites > lab > "lab notebooks" gallery, one page per quarter (e.g. "26 AU").
- (2026-10-26) [via Appy] Amelia speaks Mandarin (in addition to English); use this for language questions on applications.
