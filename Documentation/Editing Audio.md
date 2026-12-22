# How to Edit Audio

This guide explains how to edit audio, from initial recording to export.

## Initial Intake Edit

When the voiceover recording is completed, the intial intake edit is the first to be done.
It's important that this edit is done well as it will have compounding effects on the video later on.

### 1. Noise Removal

The very first phase is to remove any constant background noise, particularly&mdash;white noise.

If you're using Audacity, these are the steps to follow:

1. Find the longest stretch of audio in the recording where **nothing** is happening. No shuffling, no clicks, no talking&ndash; nothing but white noise and/or humming. 1&ndash;3 seconds is usually enough, but longer is preferred.
2. Select that bit of audio.
3. Go to **Effect**, **Noise Removal and Repair**, then **Noise Reduction...**
4. Click **Get Noise Profile**.
5. Select the entire audio track
6. Open the **Noise Reduction** menu again.
7. Adjust the parameters. For my setup, the settings below usually suffice.
   - Noise reduction (dB): `15`
   - Sensitivity: `6.0`
   - Frequency smoothing (bands): `6`
   - Noise: `Reduce`
8. (Optional) **Preview** the result. If the humming/white noise is still noticeable, increase the **Noise reduction** or **Sensitivity** by ~20&ndash;30%. Repeat until the audio is clean, or ask whoever recorded it to redo the session.
9. Click OK.

### 2. Cutting

If something isn't supposed to be recorded, it should *probably* be cut.
That includes stuff like transient background noise like a passing vehicle or screaming children.
Though commonly, it'll be sniffing/coughing, shuffling, accidental impacts, failed takes, and bloopers.

Bloopers especially are almost never kept in, at least not in audio-only form.
They rarely add anything to the video, and they break the flow of the script.
That said, breaking the flow using this *may* be beneficial **if** you know what you're doing.

### 3. Shaving

Shaving the audio doesn't have to be done as a separate pass from the cutting as you're essentially still doing the same thing (cutting) but for a different purpose.
Shaving is done specifically to tighten the voiceover recording such that it feels like one natural flow of speech.

Oftentimes, a recording will have longer-than-usual pauses in between lines as the person doing the voiceover may still be processing the best way to deliver the line.
There are also times when gaps between words feel slow to listen to, even though they're perfectly normal in an on-camera speech.
So to keep the pace tight, we keep the speech going at a steady pace while keeping it sounding natural.

This may mean cutting&mdash;or sometimes *adding*&mdash;short pauses and breaths between phrases to maintain a natural, steady flow.
If it's especially bad, it might even mean doing another take.

The rule of thumb is that if a phrase in the recording sounds unnatural, it probably warrants another pass to either tighten or loosen the flow of speech.

## Exporting

Use these settings when exporting a video in DaVinci Resolve. You can find them in the **Audio** menu in the **Render Settings** sidebar in the **Deliver** tab.

| Setting | Value | What does this do? | Reason for the value |
| --- | --- | --- | --- |
| Codec | AAC | It's how the audio is formatted internally. | AAC is the standard. |
| Bit Rate Strategy | Constant Bit Rate | The method used to set the audio quality. | *N/A* |
| Track Data Rate | 320 Kb/s | How much detail to include in the rendered audio. | Gives enough information for YouTube to use in its audio compression. |
| Render one track per channel | OFF | *Self-explanatory* | We want all tracks to be mixed into just one audio channel for the final export. |
| Output Track 1 | Bus 1 (Stereo) | Which track(s) to include in the exported video. | *N/A* |
| Normalize Audio | Optimize to standard | The method used to ensure the audio isn't too loud or quiet. | "Normalize to standard" bases on the track's highest peak, resulting in a quieter track than intended. |
| Standard | YouTube | The normalization standard that defines the target level and loudness. | This preset ensures that YouTube won't do another normalization pass on its own, possibly affecting audio quality. |
| Output Track 1 | ON | Outputs Track 1. There may be more than one of this same option if you added more output tracks above. | *N/A* |
