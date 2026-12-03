# HDR Research App

**Design visual perception experiments for SDR and HDR displays.**

Preview the stimulus and trial sequence before running a study. Build a stimulus, choose what changes between trials, then rehearse and review the responses in the same app.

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

## What you can do

### Build the stimulus you need

Layer shapes, text, gratings, Gabor patches, images and video on reusable layouts. Set the color, requested luminance and size of individual objects. Compare surrounds in the quick color and lightness examples, or explore texture contrast and spatial frequency in the pattern examples.

![Template Editor with a pink surround selected and its luminance and CIELAB controls beside the canvas.](media/00-editor.png)

### Compare originals without building every pair by hand

Bring in image or video originals from files, folders or the Library. Review image pairs or trimmed video intervals, including both presentation orders, before applying the design. Here, three generated grayscale ramps produce six presentations.

![Six ordered pairs of three grayscale ramps in the comparison Grid, with the selected pair shown larger.](media/06-media.png)

### Rehearse responses and measurements

Set up forced choice, preference, matching, yes/no detection or an ordered rating scale. Explore adaptive luminance trials with Staircase or QUEST in Pilot. For studies that need display measurements, Guided Measurement walks through selected targets and saves readings for review. **Test/demo** simulates a meter so you can rehearse that workflow without hardware.

Screenshots illustrate the interface in SDR. Practice choices and simulated readings are for rehearsal. Calibrated display-output claims require measurements.

## What’s next

- **First-use workflow.** Make it easier to create a first Study, understand checks, and recover from interruptions. Improve layout and keyboard access across window sizes.
- **Display and instrument qualification.** Verify HDR presentation timing, calibration, meter capture and saved research results on selected hardware.
- **First external builds.** Prepare an installable app, a getting-started guide and a clear list of supported displays and instruments.

Developed by **Fernando Voltolini de Azambuja**.
