## What's new?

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

