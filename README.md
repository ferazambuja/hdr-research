# HDR Research App

**A macOS app for designing, rehearsing, and executing visual perception studies on SDR and HDR displays.**

Does a colored surround change how a gray patch looks? Do viewers prefer one HDR rendering of a scene? How small a luminance change can they detect? Vision researchers and imaging teams can control what changes between trials, rehearse the procedure in Pilot, then collect and review participant responses alongside the conditions presented.

**macOS 26+ · Pre-beta showcase · No download yet**

![Study Authoring in Dark mode. Two identical gray centers sit in teal and pink surrounds. The sequence is on the left and the participant question is on the right.](media/01-authoring.png)

## From question to results

**Can the same gray look different against two colors?** In this bundled practice Study, the two centers have identical authored values. The surrounds change across four comparisons, with a short neutral field before each group.

1. **Design the comparison.** Open the color-context example and select a comparison Card. Switch between conditions to see the surrounds swap while the centers stay fixed.
2. **See the order.** Open the Trial Storyboard to inspect the question, adaptation, stimulus and response steps. Run order shows where that comparison falls in the session.
3. **Try the participant’s view.** Run a Pilot and choose the small gray square that looks redder. Then reopen **Sessions and Results** to review the choices next to the conditions. There’s no correct answer in this practice Study.

<details>
<summary>Watch the 17-second walkthrough</summary>

![Five screenshots show the color Study in Authoring, the Storyboard, the participant question, a live Pilot comparison and four valid choices in saved results.](media/workflow.gif)

</details>

<details>
<summary>Browse the walkthrough screenshots</summary>

**Trial Storyboard** · Inspect the stimulus step and its timing in context.

![The Storyboard shows the selected stimulus, the pre-trial wait and the response step.](media/02-storyboard.png)

**Participant question** · Read the prompt and response keys before the scene appears.

![The Pilot shows the question, “Which small gray square looks redder?” and the two response keys.](media/03-instructions.png)

**Pilot** · Choose one of the two gray centers as the response window opens.

![An inline Pilot presents two gray squares in colored surrounds. The operator panel shows that the response keys are active.](media/04-pilot.png)

**Saved review** · Four practice choices and two timed neutral fields appear in presentation order.

![Sessions and Results shows the four valid choices and two timed adaptation entries from the saved rehearsal.](media/05-results.png)

</details>

## Build a reusable stimulus template

Build a scene in the **Template Editor** with layered shapes, text, patterns, or media frames. Set luminance in cd/m², edit color in CIELAB, and size supported objects in millimetres or degrees of visual angle. Reuse one template across conditions. Keep a center patch fixed while changing its surround, or vary Gabor spatial frequency at fixed contrast. Add instructions, adaptation fields, and breaks in the study sequence.

![Template Editor with a pink surround selected and its luminance and CIELAB controls beside the canvas.](media/00-editor.png)

## Compare still images and video

Use your own media in a custom template or a starter layout. Add files, a folder, or Library originals. Group versions by scene, generate comparison sets, and review their position or interval order.

**Still photographs.** Does highlight roll-off change preference for the same scene? Compare two versions of one HDR photograph with a 100 or 400 cd/m² RGB channel ceiling, side by side or in sequence. Both panels use the same SDR preview curve. [Source photograph by Aaron Rust, CC0](https://github.com/aaron-rust/hdr-sample-images/blob/df0d5df406ad0dbe2124d6f2a3700fe73dd3ead7/image_gallery_hdr_sdr_raw_png_avif_jpeg/01_PNG/HDR_LIGHTROOM_BT.2020_PQ_16BIT_LOSSLESS/IMAGE_007.png)

![The same woodland photo under two highlight treatments. The sun and surrounding flare are brighter in the right-hand preview.](media/hdr-woodland-still-comparison.jpg)

**Video clips.** Compare the bundled synthetic **Moving highlight** SDR and HLG clips with identical trims and both interval orders. The filmstrip shows the motion in the SDR clip.

![A white disk moves from left to right over a gradient and four reference patches across three frames from a synthetic video.](media/moving-highlight-filmstrip.png)

<details>
<summary>See the image comparison editor</summary>

![The comparison Grid shows six ordered pairs of three synthetic grayscale ramps, with one pair selected.](media/06-media.png)

</details>

## Research tasks and analysis

| Task in the current build | What you can investigate |
| --- | --- |
| **Spatial n-alternative forced choice (nAFC) and temporal AFC** | Ask which location or interval contains the target. Use 2AFC or larger spatial choice sets and fit logistic or Weibull psychometric functions to eligible scored data. |
| **Directional comparison** | Ask which stimulus looks brighter or stronger. Estimate the point of subjective equality (PSE) and just-noticeable difference (JND) from the test-versus-reference choices. |
| **Image and video preference** | Ask which rendering a viewer prefers. See choice counts and fit Bradley–Terry or Thurstone models for pairs, or a Luce model for larger eligible sets. |
| **Yes/no detection** | Mix signal and catch trials to estimate hit and false-alarm rates, sensitivity (d′), and response criterion. |
| **Ordinal ratings** | Collect ordered judgments of qualities like perceived contrast. Review frequencies and fit ordinal models with optional participant or item random intercepts. |
| **Matching and adjustment** | Let participants adjust a property until it matches a reference. Review the final values and the adjustment history. |
| **Adaptive threshold Pilots** | Use Staircase or QUEST for scored spatial 2AFC with one luminance endpoint. Each response informs the next level. Review the saved trajectory and threshold estimate. |

Review choices alongside the conditions and alternatives presented. Export supported trial and results tables to CSV and analyses to JSON for R or Python. Formal runs can produce a portable **Evidence Bundle** with the frozen study, schedule, stimulus definitions, responses, and applicable measurements. Planned extensions include longer media sequences, ties, and additional media rating methods.

<details>
<summary>See a saved threshold fit</summary>

A logistic fit from simulated responses shows the estimated threshold and its confidence interval, with JSON and CSV export.

![Saved psychometric fit in Dark mode with a response curve, confidence interval, and JSON and CSV export controls.](media/psychometric-fit-simulated.png)

</details>

## Measure what reaches the participant

Connect a **Colorimetry Research CR-250 spectroradiometer** over USB serial to characterize the display and measure spot luminance, chromaticity, and XYZ. **Guided Measurement** connects eligible rendered targets to their study conditions and intervals. For a requested 50 cd/m² patch, closed-loop correction can adjust display drive and remeasure to check the study’s tolerance. Review the requested value, applied command, and meter reading side by side. **Test/demo** simulates the meter for rehearsal.

Today you can present your own images or clips in a study with a declared uniform measurement target. A planned extension would let you designate a region of the study image or video itself as the target and check its output against a requested value. This requires a defined meter footprint and sampling method. Physical CR-250 qualification is ongoing.

Screenshots and illustrations on this page are in SDR. Display output in a study depends on the participant display and the viewing setup.

## What’s next

- **First-use workflow.** Make it easier to create a first Study, understand checks, and recover from interruptions. Improve layout and keyboard access across window sizes.
- **Display and instrument qualification.** Verify HDR presentation timing, calibration, meter capture and saved research results on selected hardware.
- **First external builds.** Prepare an installable app, a getting-started guide and a clear list of supported displays and instruments.

Developed by **Fernando Voltolini de Azambuja**.
