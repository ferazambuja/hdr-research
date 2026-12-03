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

## Questions you can investigate

### How does the surrounding scene change appearance?

Keep a center patch fixed while swapping a bright and dark surround, then ask which center looks lighter. Reusable layouts let you hold color, luminance, size or position fixed while you vary the property you want to study. The bundled examples also show how to change a texture surround or compare Gabor patches with different stripe frequencies.

![Template Editor with a pink surround selected and its luminance and CIELAB controls beside the canvas.](media/00-editor.png)

### Which rendering of a photo or clip do viewers prefer?

Compare two tone-mapping or highlight treatments of the same scene. Present stills side by side or compare trimmed clips in sequence. Generate pairs from files, folders or the Library, and show each pair in both orders so one treatment does not always appear on the left or first. The example below uses three generated ramps to make six ordered presentations.

![Six ordered pairs of three grayscale ramps in the comparison Grid, with the selected pair shown larger.](media/06-media.png)

### When is a difference visible, and how strong does it look?

Ask viewers to pick the interval containing a target, report whether it appeared at all, or rate the strength of an effect on an ordered scale. If the question is how bright a test patch must be to look like a reference, let viewers adjust it in a matching task. For scored two-choice luminance Pilots, Staircase and QUEST adapt the next level to the answers so you can explore where detection becomes reliable.

### Does the display deliver the luminance the study calls for?

For a study that depends on emitted light, use Guided Measurement to present selected targets and review meter readings alongside the requested values. For example, check a patch at the intended luminance before interpreting responses as a function of display output. **Test/demo** simulates the meter so you can practice capture and review without hardware.

Screenshots show the interface in SDR. Bundled practice examples illustrate study design, and simulated readings illustrate the measurement workflow. Physical luminance and color depend on the display and viewing setup.

## What’s next

- **First-use workflow.** Make it easier to create a first Study, understand checks, and recover from interruptions. Improve layout and keyboard access across window sizes.
- **Display and instrument qualification.** Verify HDR presentation timing, calibration, meter capture and saved research results on selected hardware.
- **First external builds.** Prepare an installable app, a getting-started guide and a clear list of supported displays and instruments.

Developed by **Fernando Voltolini de Azambuja**.
