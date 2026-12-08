# HDR Research App

**HDR Research App is a macOS application for designing, rehearsing, and running visual perception studies on SDR and HDR displays.**

Build reusable stimuli from shapes, patterns, images, and video. Decide what varies across trials, how it’s presented, and how participants respond. Review the design, responses, and applicable display measurements together for analysis and export.

**macOS 26+ · In development**

[Template tools](#build-a-reusable-stimulus-template) · [Display setup](#present-on-the-display-you-choose) · [Image and video](#compare-still-images-and-video) · [Research tasks and analysis](#research-tasks-and-analysis) · [Display measurement](#measure-what-reaches-the-participant) · [Availability](#availability)

## Build a reusable stimulus template

Start with a blank template or adapt a saved one. Arrange the objects in the Template Editor and edit their properties in one inspector. The same editor works for an isolated detection target, a textured surround, or a frame for comparing your own images.

- **Stimulus objects.** Layer circles, squares, text, and image or video frames. Apply solid fills, Gabor patterns, checkerboards, linear or radial gradients, concentric rings, and noise.
- **Pattern controls.** Set Gabor frequency, envelope, orientation, phase, and contrast. Use cycles per degree for angular stimuli and independent colors for supported two-color patterns.
- **Color and luminance.** Specify color in Display P3 RGB, CIE xyY, CIELAB, ICtCp, JzAzBz, or JzCzHz. Set luminance in cd/m² where the color mode supports a separate luminance control.
- **Size units.** Size objects relative to the stimulus area, in millimetres on the screen, or in degrees of visual angle (degVA).
- **Reuse a template.** Attach the same saved layout to multiple study cards. In each card, choose which objects stay fixed, vary by condition, or serve as response targets.

![Template Editor in Dark mode with the Add objects palette open. A Gabor, checkerboard, concentric rings, and other stimuli sit on the alignment grid beside color, sizing, and position controls.](media/template-editor-pattern-gallery.jpg)

## From a template to a study

Start a study from a saved template, or attach it to a card alongside other layouts. Add conditions, timing, adaptation fields, and response tasks. Inspect the sequence in **Trial Storyboard** and rehearse in **Pilot**. The saved trial order and randomization seed help you reconstruct a session. Practice responses stay available for review and are excluded from research analysis.

In this color-context study, one template supplies two gray centers and their surrounds. Four comparisons hold the centers fixed while changing the surrounding colors, with a brief neutral field before each group.

![Study Authoring in Dark mode. Two gray centers sit in teal and pink surrounds, with the trial sequence next to the preview.](media/01-authoring.png)

<details>
<summary>See the 16-second app demo</summary>

![A short app demo shows the Template Editor’s pattern gallery, a color-context study in Trial Storyboard, a live Pilot comparison, and the saved practice responses.](media/workflow.gif)

</details>

## Present on the display you choose

Use one screen or choose a separate fullscreen participant display. At a two-screen desk, the participant can see the stimuli on an external SDR or HDR display while the researcher monitors the session on the Mac.

- **Frame the template.** The canvas is the stimulus area inside a template. Choose a preset or custom aspect ratio, then preserve that frame with space around it as needed, or let the layout use the whole presentation area. Relative sizes and positions follow the chosen area.
- **Keep the intended size.** A 20 mm target uses the selected display’s calibrated pixel density, so it can keep its width across screens with different resolutions and physical sizes. Angular sizing also uses the participant’s eye-to-screen distance.

Preview a connected display or enter a planned display’s resolution and dimensions. Before collecting data, ruler-check the participant display, including after an external display mode change. A physically sized target can be clipped if the presentation area is too small.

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

Use a **Colorimetry Research CR-250 spectroradiometer** to compare the light a study target calls for with the light the participant’s display emits.

- **Measure luminance and color.** Guided Measurement links each eligible reading to its study condition and interval. Use **Test/demo** to rehearse with simulated readings.
- **Match your requested luminance.** For supported targets, the app adjusts the display setting and remeasures until the reading is within your tolerance or the app reports why it stopped.
- **Review what the display emitted.** See the requested luminance, the applied setting, and the meter reading. Results label correction readings separately from measurements taken during the trial.
- **Use your own images or clips.** Measure a separate uniform target in the study today. Measuring a selected region of the image or video itself is planned.

Screenshots and illustrations on this page are in SDR. Display output in a study depends on the participant display and the viewing setup.

## Availability

HDR Research App is in development. Release notes and downloads will appear here when available.

## What’s next

- **First-use workflow.** Make it easier to create a first Study, understand checks, and recover from interruptions. Improve layout and keyboard access across window sizes.
- **Display and instrument qualification.** Verify HDR presentation timing, calibration, meter capture and saved research results on selected hardware.
- **First external builds.** Prepare an installable app, a getting-started guide and a clear list of supported displays and instruments.

Developed by **Fernando Voltolini de Azambuja**. [Engineering case study](https://ferazambuja.github.io/hdr-platform/)
