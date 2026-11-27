# Make presenter video clips

## Split each script to the clip cap

- Ask the generator for one clip at a time and keep each script short enough to finish inside the clip length of about 10 seconds because the duration cannot be set.

- Split a script that would run longer than the cap across two or more clips and end each part at a sentence boundary so no clip is cut or rushed.

- Keep the narration pace natural and leave a margin at the end so the last word does not land on the final frame.

- Surface the cap conflict before generating when the brief asks for one continuous shot with no cuts or an exact duration over the cap and proceed only on the choice the user makes.

- Try a different voice or character snapshot when the same clip fails repeatedly with a server error and do not conclude the service is down until another snapshot also fails.

## Keep the look identical across clips

- Copy the locked character description word for word into every clip prompt and do not let the generator improvise a detail such as a beard or an accessory that was not in the reference.

- Keep the same background, palette and framing in every prompt so the clips cut together as one series.

- Compare the logo shape and any lettering on the character clothing across every clip in the series, not only within one clip, and regenerate a mismatched clip with the logo description copied from the correct clip.

- Put on screen text only where the series allows it and name the allowed text in the prompt so the generator does not add stray words to a panel.

- Read a reference image the user supplies as a specification only and do not feed it to the generator as an input image when it would change the layout or the character style.

- Change one attribute at a time when the user asks for one change and recheck every other attribute after the change because a fresh generation can rework logos and layout that were already correct.

## Verify every logo frame by frame

- Check every logo in the clip at the start, in the middle and at the end because a logo can look right in one frame and duplicate, morph or lose a part in another.

- Reject a clip where a logo carries stray text, where two copies of one logo appear, where one logo turns into another, or where a letter peeks out from under a pasted logo in an early frame.

- Generate the clip without the logo when the generator redraws a reference logo wrong.

- Composite the exact reference logo file onto the finished clip instead of asking the generator to draw it again.

- Match the pasted logo to the size, position and motion of the place it belongs and keep its opacity and blending close to the surrounding art so it does not look like a sticker pasted on top.

- Check the composited logo orientation against the reference file before delivery.

## Verify every clip before delivery

- Transcribe the full audio of each clip and compare every word with the script because a word can drop mid sentence while the ending sounds complete.

- Check the brightness of the last frame against a mid video frame and fix a fade to black before delivery.

- Check the timing of the last word and rework the clip when the last word lands on the final frame.

- Show the user only a clip that passed every check in this skill and name any defect you found and fixed.

## Join clips and deliver a playable file

- Join clips with a short dissolve of about 0.2 seconds and do not use a black gap or a frozen frame at a join because either one can cut the audio.

- When adjacent clips differ in framing or composition, do not dissolve directly across the join. First match the framing by zoom or crop so the face and logo align, or use a slide transition, then check the join frame by frame for a double image and transcribe the audio across the join.

- Transcribe the audio across every join and rework the join when words overlap or a word is cut.

- Encode the delivered file so the user phone can play it and use the yuv420p pixel format for the final file.

- Keep the delivered file small enough for the chat app the user will open it in and send a link when the file itself is too large to send directly.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Record a short voice reference when the narration voice matters and compare each clip against it.

- Build a still reference frame first and reuse it as the visual anchor for the series.

- Split a long explanation into a numbered clip series instead of rushing one clip.
