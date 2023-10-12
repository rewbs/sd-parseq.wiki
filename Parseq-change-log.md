## What's new?

### Version 0.1.111
* New "raw schedule" export section which allows you to copy & paste schedules generated in Parseq with ComfyUI (via [FizzleDorf's custom nodes](https://github.com/FizzleDorf/ComfyUI_FizzNodes)) or directly in plain Deforum.
* The following fields can now be controlled with Parseq: `clipskip`, `noise_multiplier`, `cadence_flow_factor`, `redo_flow_factor`
* You can now optionally show prompts and interpolated values at keyframes in the grid (see screenshot)
* You can shift all audio events by a fixed number of ms. This is useful when an algorithm detects events with a consistent offset.
* Fix: The audio event counter is correctly reset when you clear events.
* Fix: the defaults for the cn_N_end_guidance fields is now 1 instead of 100.

### Version 0.1.102
* cheat sheet for hotkeys
* some buttons to make scrolling and zooming less of a mystery. 🙂

### Version 0.1.99
* Fractional FPS and BPM are now supported
* All the Biquad filter options are now exposed
* Minor darkmode fixes to text in keyframe dialogs

### Version 0.1.92

* Dark mode. Toggle it from the button in the header. I have almost certainly missed some colours that need to be updated, so let me know if you spot anything that needs to be adjusted. Help very welcome – for the bits that aren't handled by MUI, [the colour schemes are defined in this file](https://github.com/rewbs/sd-parseq/blob/master/src/theme.ts).
* Import prompts. Supported formats are Deforum-style JSON (`{"frame number":"prompt"...}`) or flat files. Negative prompts split out using `--neg` as the separator within the prompt. Imported prompts are added to existing prompts (no prompts are removed).
* Hotkeys. Currently supported are:
  * `ctrl/cmd-z` to undo, `shift-ctlr/cmd-z` to redo
  * `space` to play/pause audio reference
  * `shift-space` to play audio reference from start
  * `ctrl-space` to play audio reference from last pause position
  * `shift-a` to add marker at current playback position.
* Add functions `info_match_since()` and `info_match_until()`.
* A brief description of what changed is visible for each version in the browser view for a given document.

### Version 0.1.82

* Live function documentation with examples: https://sd-parseq.web.app/functionDocs
* New functions `computed_at()` , `info_match_gap()`, `info_match_progress()`, `recompute_if()`. See above docs for details.
* Prompt frame positions are automatically updated if frame lock is seconds/beats and fps/bpm is changed. So no need to reposition all your prompts if you change from 20 to 30 fps.
* New context variable `last_frame`, which returns the last frame number.
* New delta parameter on the `bez()` function, so you can specify the end value as a delta of the start value.
* Allow maths expressions when editing value cells. Note that expressions are not persisted: the value is calculated immediately and the result is persisted.
* An option to generate Parseq data that will result in the animation being rendered in reverse.
* Choose whether common prompts should be appended or prepended option.

### Version 0.1.69

| Common prompt  & reorder prompts | Mini footer | `posneg()` functions | Named bezier curves | Noise functions | Bezier offset override |
|--- |--- |--- |--- |--- |--- |
| [<img src="https://github.com/rewbs/sd-parseq/assets/74455/2f7c5fc0-1a0e-4a70-b9ae-7fd683bcb0de">](https://github.com/rewbs/sd-parseq/assets/74455/2f7c5fc0-1a0e-4a70-b9ae-7fd683bcb0de) | [<img src="https://github.com/rewbs/sd-parseq/assets/74455/815153c4-146b-4c94-bd49-943d4e86106c">](https://github.com/rewbs/sd-parseq/assets/74455/815153c4-146b-4c94-bd49-943d4e86106c) | [<img src="https://github.com/rewbs/sd-parseq/assets/74455/8a868b63-6a2e-4fed-ae3f-eafdb43f9d39">](https://github.com/rewbs/sd-parseq/assets/74455/8a868b63-6a2e-4fed-ae3f-eafdb43f9d39) | [<img src="https://github.com/rewbs/sd-parseq/assets/74455/96ba656b-b8e4-471d-beef-395513c5ade8">](https://github.com/rewbs/sd-parseq/assets/74455/96ba656b-b8e4-471d-beef-395513c5ade8) | [<img src="https://github.com/rewbs/sd-parseq/assets/74455/3897c0bb-c934-42f8-970f-f51ee22fb2d1">](https://github.com/rewbs/sd-parseq/assets/74455/3897c0bb-c934-42f8-970f-f51ee22fb2d1) | [<img src="https://github.com/rewbs/sd-parseq/assets/74455/eaeee0ec-5c94-47cb-8bd5-12cd9814ae2b">](https://github.com/rewbs/sd-parseq/assets/74455/eaeee0ec-5c94-47cb-8bd5-12cd9814ae2b) |

* Prompt changes no longer trigger so many saves & re-renders while you're typing, so you should see fewer slow-downs when typing your prompts  (except with >10 prompts which can still be slow - still working on that…)
* If you have 2 or more prompts, you can now add a **common prompt** which is appended to the end of every prompt. No more copying & pasting common text across all your prompts!
* Added button to **re-order prompts** based on their start position.
* When importing a TimeSeries from audio, you can now see the **spectrogram** below the normal waveform.
* The footer can be unpinned so that it reduces to a **single-line footer** that expands on hover.
* New functions `posneg("prompt", weight)` and `posneg_lora("loraName", weight)` which automatically **copy prompt fragments between the positive and negative prompt** depending on whether weight is a positive or negative number, to save you having to mess around with if/else statements. [Example here](https://www.youtube.com/watch?v=fgiev3A93RU) (video description has link to parseq doc).
* Tired of messing around with `x1,y1,x2,y2` when tweaking your bezier curves? You can now reference a **curve name** like `bez(c="easeOut")`.  Supports all values on https://easings.net/ except elastic an bounce, plus some convenience aliases. See [the code for the full list](https://github.com/rewbs/sd-parseq/blob/master/src/parseq-lang/parseq-lang-ast.ts#LL948C18-L948C18). You can still work with the values from https://cubic-bezier.com/ if you don't like any of the pre-defined curves. 
* New **smooth noise** functions: 
   * `smrand()`, which is a simplex noise generator (smooth noise). Can take args min, max and sm which is a smoothing factor from 1 to 100.
   * `perlin()` which is essentially the same thing but using a perlin noise generator, another kind of smooth rand.
   * `vibe()` which plots points at random intervals and draws bezier curves between them. You can use args `min` and `max` to define the value range for those points, `pmin` and `pmax` to define the distance range between the points (or just `p` to override them to a single value), and the same `c` or `x1,y1,x2,y2` args as `bez()` for defining the shape of the bezier curves.
* New `os` optional offset argument on bez() to override the render position of the current curve. 0 represents the start of the curve and 1 the end.












### Version 0.1.61
* Experimental camera movement preview section. Enjoy!

https://github.com/rewbs/sd-parseq/assets/74455/03a18a78-e804-4e90-a061-1d9c1d063564

* Improved load dialog with autocomplete.
* /raw route, to output only rendered JSON ([example](https://sd-parseq.web.app/raw?parseq=%7B%22meta%22%3A%7B%22generated_by%22%3A%22sd_parseq%22%2C%22version%22%3A%220.1.57%22%2C%22generated_at%22%3A%22Wed%2C+24+May+2023+14%3A04%3A59+GMT%22%7D%2C%22prompts%22%3A%5B%7B%22name%22%3A%22Prompt+1%22%2C%22positive%22%3A%22A+cluster+of+beautiful+%28strange%29+%28fungus%2C+lychen%2C+mushroom%3A1.1%29+in+a+lush+forest%2C+cinematic+lighting%2C+%28photorealistic%29%2C+depth+of+field%2C+macro+photography.%22%2C%22negative%22%3A%22cropped%2C+watermark%2C+logo%2C+text%2C+signature%2C+copyright%2C+writing%2C+letters%2C%5Cnlow+quality%2C+artefacts%2C+bad+art%2C+poorly+drawn%2C+lowres%2C+simple%2C+pixelated%2C+grain%2C+noise%2C+blurry%2C%5Cncartoon%2C+computer+game%2C+video+game%2C+painting%2C+drawing%2C+sketch%2C%5Cndisfigured%2C+deformed%2C+ugly%22%2C%22allFrames%22%3Atrue%2C%22from%22%3A0%2C%22to%22%3A119%2C%22overlap%22%3A%7B%22inFrames%22%3A0%2C%22outFrames%22%3A0%2C%22type%22%3A%22none%22%2C%22custom%22%3A%22prompt_weight_1%22%7D%7D%5D%2C%22options%22%3A%7B%22input_fps%22%3A20%2C%22bpm%22%3A120%2C%22output_fps%22%3A20%2C%22cc_window_width%22%3A0%2C%22cc_window_slide_rate%22%3A1%2C%22cc_use_input%22%3Afalse%7D%2C%22managedFields%22%3A%5B%22strength%22%2C%22seed%22%2C%22translation_x%22%5D%2C%22displayedFields%22%3A%5B%22translation_x%22%5D%2C%22keyframes%22%3A%5B%7B%22frame%22%3A0%2C%22zoom%22%3A1%2C%22zoom_i%22%3A%22C%22%2C%22seed%22%3A3272688462%2C%22strength_i%22%3A%22S-pulse%28p%3D4b%2C+pw%3D1f%2C+a%3D0.15%29%22%2C%22seed_i%22%3A%22S%2Bf%22%2C%22translation_x%22%3A16%2C%22translation_x_i%22%3A%22prev_computed_value+%2B+%5Cn++S*abs%28sin%28p%3D2b%2C+ps%3D0.25b%29%5E5%29%22%7D%2C%7B%22frame%22%3A160%7D%5D%2C%22timeSeries%22%3A%5B%5D%2C%22keyframeLock%22%3A%22beats%22%7D&docId=dummy-doc-id)). Useful for testing and batch Deforum settings generation. Note that rendering is still all done client-side so this won't work as a curlable API, because you need to hit it with a javascript enabled browser. Works well with headless browsers e.g. playwright. 

### Version 0.1.57
* Biquad filter available on reference audio.
* Loads of new maths functions and constants (`_cos`, `_sin`, `_tan`, `PI`, `E` etc...). Note that unlike `sin`, `sq`, `saw`, `pulse` and `tri`, these new ones starting with `_` are plain maths functions, *not oscillators*.
* Allow creating new doc from existing doc ("clone current document" in the new dialog)
* Fixes to revert operations (prompts correctly restored on revert).
* Rework file browser UI: easier to list all documents and drill down into versions for a given document, add button to delete document, enable cloning specific version to new doc.
* Database management tools (import/export/clean/delete the full parseq database).
* Frame number now visible in grid even when locked to beats/seconds.
* Improve performance of load dialog (file list populated within ~1s with 300+ documents)
* Improved decimation algorithm for timeseries.
* Add an obvious shortcut to edit the final frame for those who thought Parseq was limited to 119 frames. 🙂

### Version 0.1.53

* All functionality from the Audio Analyser has been moved into other parts of the UI. The audio analyser is now deprecated and will be removed in upcoming versions.
* Load any custom time series for use in your Parseq formula. This means you can import any sequence of numbers to use within Parseq, and assign that sequence directly to a field or manipulate it within a formula. Load time series from CSV or from audio. Post-process the time series with smoothing, range exclusion, clamping and normalisation. 
* Extract amplitude or estimated pitch from audio data into a time series. Integrated low/high/band-pass filter to pre-process the audio before the extraction.
* Audio event detection and event-to-keyframe generation is integrated into the Reference Audio section. You can also manually add events (double-click), remove events (shift-click) and drag events. Batches of generated keyframes can have custom labels, so you can distinguish e.g. bassdrum events from snaredrum events, and act upon those frames specifically in bulk edits (see below).
* Lock keyframes to their position in beats or seconds, so that if you change the FPS or BPM, your keyframes stay anchored in the same desired "position" (not the same frame).
* New "bulk edit" dialog, so you can quickly modify all frames that match a particular pattern.
* Add frames dialog improved: you can easily add frames every N frames/beats/seconds.
* Delete frames dialog improved: you can delete all frames matching a pattern.

### Version 0.1.50

* Major performance improvements. It should now be possible to work with 1000s of frames without the UI flaking out. For some techniques to improve the UX when working with large documents, see below.
* By popular demand, you can now load an audio file and see it alongside your keyframe data. Zoom, pan and markers are synchronized. This is **not** yet a full integration of the audio Analyser: you'll still need to use the Analyser tool for beat detection, audio event detection & pitch detection.
* Optionally enable markers to show beat positions on graph and audio waveform, given the document's BPM and FPS.
* Time units in the visual views can be switched between frames/seconds/beats.
* New `rand()` function for generating random values, optionally with seed for recreatability. See below for details.
* Buttons to quickly switch the managed fields to none, all, or currently used fields.

Here's a short video demonstrating some of the above (no sound):

https://user-images.githubusercontent.com/74455/228861184-755fd83c-3808-478b-974a-dd0736021537.mp4


### Version 0.1.45

* You can now mix & match Parseq-managed schedules with Deforum-managed schedules, and choose whether the prompt should be managed by Parseq or Deforum.

<img width="500"  src="https://user-images.githubusercontent.com/74455/222583867-898f3763-481c-490a-ac93-6f9918bca416.png" alt="Parseq%20-%20parameter%20sequencer%20for%20Stable%20Diffusion" />
   
   * **Note:** Delegating prompts to Deforum requires the latest Deforum extenion. Make sure you update! You should a table like this in your A1111 CLI output to help describe what is managed by Parseq vs Deforum:

<img width="500"  src="https://user-images.githubusercontent.com/74455/222584674-6fcfe3ed-dd50-4b55-9465-d07bf97c216f.png" />

* The prompt visual timeline is now clickable (you can move and resize prompts)

https://user-images.githubusercontent.com/74455/222586254-3a776276-64aa-4779-9d04-0e8c4d4dcaf8.mp4

* Initial implementation range selection in the grid. Works for deletion only – **not** copy/cut/paste. 
* Delete keyframes dialog accepts lists and is pre-populated based on the range selection.



https://user-images.githubusercontent.com/74455/222586768-05073ce8-70d5-4b35-b2a9-88ed27822c46.mp4



### Version 0.1.40

* Improved UI with duplicated elements moved to footer.
* Revamped prompt management. Add unlimited prompts with defined frame ranges, and flexible [composable diffusion](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#composable-diffusion) weighting for overlapping prompts.
* New "Preview" section, allowing you to quickly see the value of all fields and the fully rendered prompt on each frame.
* Create new documents from templates (including a "blank" template). Only 2 templates available for now, suggestions / contributions welcome.
* UI improvements to grid: coloured columns, auto-resizing to match row count.
* Optionally show markers on graph, including prompt start/end positions and grid cursor location.
* Added functions `ceil()` and `floor()`, and variables `s` (current position in seconds) and `b` (current position in beats).


### Version 0.1.22

* Added an [audio analyser](https://sd-parseq.web.app/analyser). Use it to generate keyframes and values based on beats, events and pitch of an input audio file. Experimental! Details in documentation.
* Added an "info" field on keyframes so you can keep track of what each keyframe represents.
* New functions and variables available in your formula: `prev_computed_value`, `slide(from, to, in)`, `info_match(regex)`, `info_match_last(regex)`, `info_match_count(regex)`. Details in documentation.
* Full parseq expressions can now be used directly in the prompts.
* Blank values are now permitted on the first and last frames (will use closest value or default value if none specified).
* Oscillator functions can now all take a `limit` (`li`) argument to limit the number of repeated periods.
* Support for new Deforum A1111 schedules (antiblur, hybrid comp). Sampler schedule is not available for now in Parseq (but you can use it directly in Deforum alongside your Parseq manifest).


### Version 0.1.14

* If you sign in at the top right (only Google sign-in supported for now, raise a feature request if this is too limiting), you can use 2 new upload features.
* Once signed in, you can now easily create a sharable URL for your parseq doc from the `Share...` dialog.
* Also once signed in, you can upload the rendered output to a URL. With the latest version of the A1111 extension, you can refer to this URL in the Parseq manifest textbox, so you don't have to keep copying the full JSON data back and forth.
* Sparklines are now clickable, so you can show/hide data more easily.
* A simple Parseq document "Browser" is accessible from the `Load...` dialog that lets you see all the docs and versions in your local storage a bit more easily.


### Version 0.1.0

* Parseq script mode is now deprecated, and Deforum integration mode is the default. I will no longer develop the Parseq script for a1111, focussing instead on making Parseq play well with the Deforum extension for a1111. The Parseq script was destined to only ever be an inferior version of the Deforum extension. If you need to work with the legacy parseq script variables, you can try here: https://sd-parseq.web.app/legacy .
* New document management, peristed to local storage, with options to revert, share & import. Keyframe data is no longer stored in the URL (this caused issues on some browsers). 
* New editable graph! You can add and update keyframes directly on the graph.

