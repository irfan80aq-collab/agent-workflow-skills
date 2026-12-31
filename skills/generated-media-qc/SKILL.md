---
name: generated-media-qc
description: "Check generated clips and still images against the locked character, outfit continuity, script, voice, pauses, motion and watermark spec before download, send, schedule or post."
---

# Check generated media before posting

## Check a generated clip before download

- Play the clip inside its generator before you download it.

- Treat download as a delivery step, not as a QC gate. A clip that lives only in the generator can still be played, watched, and judged there.

- Do not accept the generator preview thumbnails or sampled frames as your check. Sampled frames can miss the one wide shot where the fault is visible.

- Extract your own frames from the clip. Take frames at the start, early in the clip, in the middle, late in the clip, and from every wide shot.

- Listen to the full audio track in the same pass. A clip can look right and still carry wrong dialogue or no usable dialogue.

- Count the characters in each shot, especially in wide shots where two characters share the frame.

- Compare face, hair, outfit, and beard or other stable features for every character in the shot. The same character appearing twice in one shot is a fail, even when each copy looks fine alone.

- Check the action each character performs against the script for that shot. A character who both passes and receives the same object in one shot is duplicated, not a camera angle.

- Do not leave a track unchecked because someone else may see it later. Check the visual track and the dialogue track yourself in the same QC pass.

- Read the script line by line and compare each spoken line and each subtitle line against it.

- Flag any repeated word, dropped word, or garbled phrase in the dialogue or in the subtitles. Exact wording matters, so do not accept a close paraphrase as a pass.

- Match each line to its speaker. A line spoken by the wrong character is a fail, even when the words are correct.

- Check spelling in every subtitle line. A spelling error in a subtitle is a fail on the same footing as a wrong speaker.

- Pass a clip only when your own frames show no duplicated character, your line by line check shows correct dialogue, correct speaker and correct subtitles, the pause and corrected pronunciation checks below pass, and the joined-file checks below pass where the clip belongs to an episode.

- Check pause length as its own fault in dialogue clips. Listen for dead air before, between and after lines, and measure the longest silence and how much a tight trim removes. Speech should fill the clip the line was written for. A joined story that loses a large share of its length to pause trimming was padded with silence, so regenerate or re-cut with the line filling each clip instead of passing the visuals and leaving the pauses for the user to find. Record the longest pause and the trimmed duration in the verdict.

- Apply the line corrected pronunciation word list to the script fed to a dialogue generator, not only to a separate voiceover. Save the corrected script in the production folder beside the clips, mark any earlier final built from the old wording as do not post, and listen to those exact words in the new render. A corrected word spoken the old way again fails the clip, and a correction that lives only in chat will be missed by the next agent or the next clip in the set.

- Regenerate only for a named fault, duplication, spelling errors, a wrong speaker, a wrong action, character drift between clips, a missing story start, an outfit or location change the script does not call for, scenes outside the saved script, the wrong motion type, a mismatched or faulty voice track, long pauses that leave the clip mostly silent, a corrected word spoken the old way, or a watermark off spec. Name the exact fault and the exact shot in the verdict.

- Accept cosmetic differences that do not change the character, the action, the words, or the speaker. Regenerating for cosmetic differences wastes generation budget and creates new faults.

- Compare every clip of a joined episode against the locked character reference and against the clip before it, not only within its own shot. A face, age or rendering style that drifts between clips, such as the same character turning cartoon partway through, fails the joined file even when each clip passed alone. Use the reference image the format locks, and reject close enough when the drift is visible at phone size.

- Verify the motion type the format requires before credits are spent on a full set. Generated real motion and a still image animated with pans or zooms are different products, and an image animated version of a motion format is a reject at the first clip, not a finished episode to be corrected afterwards.

- Listen for audio faults beyond the words, such as a continuous beep, hum, echo or a voice that differs from the locked sample voice. Compare the voice against the sample the user approved, and treat a different voice or a background tone as a fail in the same pass.

- Check the final watermark against the locked spec for that line, its exact position, size, opacity and form, on an extracted frame before showing the file. A boxed mark in a corner where the spec calls for a light diagonal or a small round logo is a fail, and the spec comes from the record, never from habit.

- Check a joined story as one story, not only as separate clips. The first clip opens the story clearly, the outfit and location stay the same across clips unless the script changes them, and the scene order follows the script. A missing story start or a dress that changes between clips fails the joined file before it is shown, even when each clip passed alone.

- Compare the joined scenes against the saved script file. Scenes that are not in that script, or that were invented from a summary, fail the check and are named as such in the verdict, never passed off as the script model work.

- Record the verdict with the clip, the frames you extracted, the dialogue lines you checked, and the reason for a pass or a regen. The next clip starts from that record, not from memory.

## Check a generated image before posting

- Open the full resolution image file and examine every person, face and element in it before you give any verdict.

- Do not judge from a thumbnail, a cropped preview or a partial glance at the headline subject.

- Check the file name first for the intended avatar, subject or order before you judge identity, and ask the user which avatar it belongs to when the original name is not visible.

- Compare every element against the relevant character lock or reference sheet first, then report per element findings before you give the verdict.

- Reject a face that reads distorted, plastic, doll like or melted, even when the outfit and setting look fine.

- Check eyes, nose, mouth, ears, hands and fingers for extra, missing or warped parts in every person in the image.

- Check skin for a waxy or plastic texture and for a face that no longer matches the locked face.

- Check the body for impossible poses, bent limbs and clothing that merges into skin or background.

- Reject an image where the face is hidden by darkness, shadow or blur, even when the rest of the scene is usable.

- Check that the main subject is lit clearly enough to read at phone size and that bright areas do not blow out the face.

- Check that no text, logo, watermark or interface strip is baked into the image.

- Check that the framing keeps the subject inside the frame with nothing important cut off at an edge.

- Pass an image only when your own full image check shows no face fault, no hidden face and no baked mark.

- Record the verdict with the image file, the faults you found or the clean check you made, and the reason for a pass or a reject.

- Send a rejected image back for regeneration with the exact fault and the exact place named, and do not regenerate the same prompt unchanged.

- Do not send, schedule or post an image that has not passed this check, and do not present an unchecked image as ready.
