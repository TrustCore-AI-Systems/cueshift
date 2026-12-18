# CueShift

**Fix subtitles that start late or drift out of sync over time.**

Adjust a constant delay and a gradual timing error independently. Preview the corrected timestamps, then save an SRT or WebVTT file. CueShift runs locally in one HTML file. You never need to load the video.

**[Download CueShift.html](https://github.com/TrustCore-AI-Systems/cueshift/raw/refs/heads/main/CueShift.html)** · [View source](./CueShift.html) · [Quick start](#quick-start)

Version **0.1.0** · Finnish interface · Works offline · No installation

## Which adjustment do I need?

| What you notice | Offset · Siirto (ms) | Drift · Lisäkorjaus (s/tunti) |
| --- | ---: | ---: |
| Every line appears half a second too early | +500 | 0 |
| Every line appears a quarter of a second too late | −250 | 0 |
| The start is correct, but subtitles are two seconds late at one hour | 0 | −2 |
| Subtitles are half a second early at the start and 1.5 seconds late at one hour | +500 | −2 |

Positive values move subtitles later. Negative values move them earlier. CueShift recalculates both ends of each cue from the original timestamps, so adjusting a value twice does not apply the correction twice.

## Quick start

1. Download [CueShift.html](./CueShift.html) and open it in a modern browser. If GitHub shows the source, click **Download raw file**.
2. Click **Avaa SRT tai VTT** to open a subtitle file up to 2 MiB. To paste text instead, click **Tyhjennä** first to clear the demo and its example offset.
3. Set **Siirto (ms)** for a constant delay. Use **−100** and **+100** to move in tenths of a second.
4. If the timing changes gradually, adjust **Lisäkorjaus (s/tunti)**. Check an early and a late line in **Esikatselu**.
5. Choose **Vie SRT** or **Vie VTT** to save a new file. **Kopioi teksti** copies the dialogue without timestamps.

## See the format conversion

With a **+250 ms** offset and **0 s/hour** drift, this SRT cue

```text
1
00:00:01,200 --> 00:00:03,850
Ready when you are.
```

becomes this WebVTT file.

```text
WEBVTT

1
00:00:01.450 --> 00:00:04.100
Ready when you are.
```

## What to check before export

- **Hae tekstistä** filters the preview only. The preview shows up to 150 matches. Exports include all cues.
- **Päällekkäin** flags overlapping or out-of-order cues for review. CueShift preserves their order.
- If a correction would move a cue before zero, export is disabled. Reduce the correction or click **Nollaa säädöt** to reset it.
- Use plain SRT or WebVTT cues separated by blank lines. CueShift renumbers identifiers. Advanced WebVTT styles, regions, positioning and inline timestamps require a full subtitle editor.

## Privacy and support

The app makes no network requests. Your original file stays untouched. Save your result before closing the tab.

If CueShift saved you a round of manual retiming, you can support development here.

<a href="https://buymeacoffee.com/fastlanedev"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" width="188"></a>

Built by [TrustCore AI Systems Oy](https://trustcore.fi/).
