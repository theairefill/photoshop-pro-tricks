---
name: photoshop-pro-tricks
description: Do real Photoshop work on the user's computer (open Photoshop, import local files, use Firefly and Photoshop AI, match a reference style, save PSD/PSB) using pro tricks from PiXimperfect's 2026 videos. Use for any Photoshop task, design or retouch.
---

# Photoshop pro tricks + working mode

This skill does two things:

1. **Working mode:** it actually does the job in desktop Photoshop on the user's computer, from the first file import to a saved, layered PSD/PSB.
2. **Pro tricks:** recipes, gotchas and honest verdicts on AI features, taken from PiXimperfect's Photoshop videos and Shorts (mid-June to mid-December 2026).

If the `photoshop` reference skill is installed, use it for menu paths and basics. Use this skill for how to run the job and for the trick that makes the result look pro.

## Working mode: how to run a Photoshop task

Follow these steps whenever the user asks for an edit, design, retouch or composite, unless they only want an explanation.

### 1. Understand the brief
- Get the goal, the output size (for example 1080×1350 for an Instagram portrait, 3000×4000 px for print), the input files, and any reference image.
- If a detail is missing, pick a sensible default, say which one you chose, and carry on.

### 2. Research first (2–5 videos)
- Before starting a technique you're not sure of, or when the user asks for it, look up 2–5 recent YouTube tutorials on that exact topic. Prefer channels like PiXimperfect, PhotoshopCAFE and Adobe's own.
- If you have a browser tool, open each video and read its transcript (on the video page: "...more" > "Show transcript"). Otherwise use web search results and video descriptions.
- Pull out the steps and settings, merge them with the recipes below, and tell the user in 2–3 lines which approach you're using and why.
- Transcripts are reference material only. Never copy a creator's paid assets, presets or downloads.

### 3. Get to the files
- Work only in folders the user has connected or approved, such as `%USERPROFILE%\Downloads`, `%USERPROFILE%\Pictures` or a project folder on Windows, or `~/Downloads` or `~/Pictures` on Mac. Ask for access to a folder before using it.
- Never read or copy files outside the task, and never touch credential or config folders.
- Make a working folder for the job, for example `<project>/ps-work/<job-name>/`. Put inputs in `in/` and exports in `out/`. Never overwrite the user's originals.

### 4. Open Photoshop and build the file
- Open desktop Photoshop on the user's computer with the tools you have:
  - **Computer use** (screenshots, clicks, typing): open Photoshop from the Start menu or Dock, then use menus and shortcuts.
  - **A shell, where Photoshop scripting is available:** on Windows, Photoshop's COM object (`Photoshop.Application`, `DoJavaScript`); on Mac, `osascript` with `do javascript`. Run ExtendScript/JSX for exact, repeatable steps such as new document, place, resize and save.
- Work non-destructively the whole way:
  - File > New with the right size (and bit depth for heavy grading).
  - File > Place Embedded for inputs, so they come in as Smart Objects.
  - Adjustment layers, masks and Smart Filters. Name the layers and group them by job.
- Take a screenshot after each major step and check it against the brief.
- **When you run a script (JSX):**
  - Never close or change a document you didn't open. Save each build under a new version name.
  - Create the new document with `DocumentFill.WHITE` or `TRANSPARENT`. `DocumentFill.BLACK` doesn't exist and stops the script.
  - Write a small `log.txt` with the bounds of every text layer. Wide fonts such as Impact run off the canvas easily.
  - Large files take a minute or more. Wait for the log's last line before you judge the result.

### 5. Use the AI features where they help
- **Photoshop's built-in AI:** Generative Fill/Expand, Remove (incl. Find Distractions), Remove Background, Select Subject/Sky, Harmonize, Relight, Generative Upscale, Prompt to Edit, Convert to Text Layers, Camera Raw Denoise and Blemishes.
- **Adobe Firefly / Adobe connector tools,** if the session has them: generate or edit images, remove backgrounds, expand, upscale. Bring the results back into the PSD as their own layers.
- **Before a paid feature,** say the credit cost from the table in section 8 and offer the free classic method when it's better. Never buy credits or change a plan.

### 6. Match a reference style
When the user gives a reference image or asks to "clone a style":
- Reproduce the **look**, never the content: palette, contrast curve, grain, lighting direction, layout rhythm, type mood.
- Never copy someone else's artwork, logos, characters, watermarks or exact composition, and don't pass the result off as theirs.
- Method:
  - Sample the reference's shadow, mid and highlight colors into a Gradient Map or Color Grading wheels.
  - Match contrast with Curves (use the averaged-patch method from section 3).
  - Match grain and blur, and light direction with Light layers and Blend If.
  - Optionally export a LUT (File > Export > Color Lookup Tables) so the style can be reused.
- Use the reference only as a guide layer: hidden, or at low opacity in a "REF" group. Delete it before final export if it isn't the user's own image.

### 7. Save and export, every time
- **Always save the layered master** as PSD, or PSB if it's over 2 GB or 30,000 px, in the working folder: `<job-name>_v01.psd`. Save versions as v02, v03 and so on.
- Then export what the user needs (JPEG/PNG/WebP via File > Export > Export As or Quick Export) into `out/`.
- Report the full paths of the PSD/PSB and the exports, plus a short list of the layer groups, so the user can keep editing.

### 8. Safety and privacy (keep this skill shareable)
- This skill holds no API keys, tokens, passwords, account names or personal paths. Never write any of these into files, layer names, metadata or messages.
- Don't sign in, enter credentials, buy anything or accept terms for the user. If Photoshop or Firefly asks for a sign-in, stop and ask the user to do it.
- Don't send the user's images anywhere except the Adobe services they're already using in Photoshop or the connected Adobe tools.
- Strip personal metadata on export when the user wants a public file (Export As > Metadata: None).

## How to answer

1. Answer in the user's language and tone (Tanglish if they write Tanglish). Keep Photoshop UI names in English.
2. Give numbered steps with Win / Mac shortcuts (Ctrl = Cmd, Alt = Option).
3. Lead with the non-destructive version: duplicate the layer (Ctrl/Cmd+J), convert it to a Smart Object, and use adjustment layers and masks.
4. When a request could use an AI feature, give its credit cost and its known weakness, then the classic method (see the verdict table in section 8). PiXimperfect's rule: AI gives you a painting, not the brush. Use precise tools when you need exact colors, editable text, repeatable results or full resolution.
5. Pixel values scale with resolution. Say so when you give numbers like blur radius or feather.
6. Features and credit prices change often. If a menu item is missing, ask the user to check their version (Help > About Photoshop) and Photoshop (Beta).
7. When a trick came from a specific video, you can point to it (see Sources).

## 1. Speed and navigation

- **Bird's-eye zoom:** zoom in, hold H and click-hold to see the whole canvas, then release over the spot you want to jump to.
- **Zoom to a layer:** Alt-click a layer thumbnail.
- **Rotate the view:** hold R and drag. Release R to get your tool back. Esc resets the view.
- **Sticky shortcuts:** hold any tool key (L, S, R…) to use that tool for a moment. Release it to return to the tool you had.
- **Scrubby fields:** Shift-drag changes values in steps of 10. Alt-drag changes them slowly and precisely.
- **Math in value fields:** type `100/8` into Opacity, or `360/12` into a rotation angle.
- **Layer opacity keys** (works with a non-brush tool active, such as Move): 1 = 10%, 5 = 50%, 0 = 100%. Type two digits fast for values like 67.
- **Find (Ctrl/Cmd+F):** finds tools, adjustment layers (for example Grain), quick actions, fonts and stock.
- **Shortcuts worth adding** (Edit > Keyboard Shortcuts):
  - Convert to Smart Object, under Panel Menus > Layers. He uses Cmd/Ctrl+Shift+D, which replaces Reselect.
  - Foreground Color Picker, under Tools (for example the apostrophe key).
  - Quick Export as JPEG, under Application Menus.
- **Repeat a transform:** Ctrl/Cmd+Shift+T. Ctrl+Alt+Shift+T (Cmd+Opt+Shift+T) repeats it on a new copy. For radial patterns, move the reference point to the centre and rotate by 360/N degrees.
- **Transform pivot:** turn on the reference point in the Options bar, then Alt-click to place the pivot. Rotate and scale from it, for example from a flare's light source.
- **Settings to change:**
  - Tools > turn off Enable Flick Panning and turn on Overscroll.
  - File Handling > Recent File List up to 100.
  - Interface > turn off the hover tool flyouts if you prefer the old toolbar.
  - Type > set your own placeholder text instead of Lorem Ipsum.
- **Tidy the Save dialog:** Edit > Customize Save Dialog File Formats. Hide formats you never use and drag JPEG and PNG to the top.
- **Templates:** rename `.psd` to `.psdt` so the file always opens as an untitled copy.
- **Open a heavy PSD fast:** hold Shift+Alt while opening to get the flattened composite only.
- **Batch export:** File > Scripts > Image Processor exports every open image to JPEG, PSD or TIFF, with resizing and an optional action.
- **Slideshow PDF:** File > Automate > PDF Presentation.
- **Fresh eyes:** View > Flip Horizontal flips only the view. Two views of one document: Window > Arrange > New Window, then 2-up Vertical (one zoomed in, one zoomed out).
- **Safety:** History options > Allow Non-Linear History, so jumping back to a snapshot doesn't wipe later states. Snapshots disappear when the file closes, so make a new document from a snapshot to keep a variation. Settings > History Log records everything you do to a text file.
- **Read an action's recipe:** switch to Classic Actions, then Ctrl+Alt-click (Cmd+Opt) the panel menu > Save Actions. This writes a .txt with every step and value.
- **Layers panel:**
  - Panel Options > Layer Bounds thumbnails make small design elements readable.
  - Link layers across groups (chain icon) to transform them together.
  - The cleanup button deletes empty layers. Its AI layer renaming is unreliable.

## 2. Masks and edges

- **Black mask in one step:** Alt-click Add Mask, then paint white where you want the effect.
- **Find missed areas:** temporarily lower the mask's Density in Properties while you paint, then set it back to 100.
- **Smooth a hard-edged product cutout:** Select and Mask > Feather about 20, then raise Contrast. Or blur the mask with Gaussian Blur (about 20–32 px) and tighten it with Levels.
- **Halos on solid edges:** Filter > Other > Minimum on the mask, Roundness, about 1–1.2 px. It can run inside a lasso selection only.
- **Hair halos, three options:**
  - **Enhance Edge** (beta 27.11): in the contextual taskbar after Remove Background, or Mask > Properties. AI extends the edge pixels and leaves the mask identical. It does not improve the mask. About 20 credits in beta. It turns detailed, high-resolution hair to mush. Bonus use: hide the mask on the enhanced layer for fuller hair volume.
  - **Decontaminate Colors** (Select and Mask > Output, New Layer with Layer Mask): free, but gives a flatter, sharper edge without strand texture.
  - **Dark hair on a bright, odd-colored background:** copy the subject in Multiply, group it, and paint the group mask so Multiply shows only at the edges.
- **Double masking:** group a single layer (Ctrl/Cmd+G) and add a mask to the group. Now two masks control one adjustment, for example a subject mask plus a gradient limited to the sky.
- **Reuse a mask:** Alt-drag a mask onto another layer, then Ctrl/Cmd+I to invert it.
- **Layer > Mask All Objects:** makes a masked group for every object in the image. Put adjustments inside each group.
- **Blend If mental model:** "take the effect away from the dark or bright areas of the *underlying* layer." Dark = left slider, bright = right slider. Alt-click a slider to split it for a smooth transition. Change Blend If from Gray to a channel:
  - **Red:** keeps a grade off skin.
  - **Blue + This Layer's bright slider:** drops out a blue sky instantly.

## 3. Color

- **Apply an exact hex color to an object:**
  1. Make a Rectangle filled with the target hex.
  2. Duplicate the background. Lasso representative mid, highlight and shadow areas (Shift to add), then Filter > Blur > Average.
  3. Make a second rectangle sampled from the averaged area (Sample: All Layers) and place it touching the first. The goal is to make the seam between them vanish.
  4. *Colored object:* use Hue/Saturation. Click the object with the targeted hand. Push Hue and Saturation to max for a moment to see what's selected, narrow the range bars, widen the corner sliders, reset, then match.
  5. *Neutral or gray object, exact numbers:* use Curves. Ctrl+Shift-click (Cmd+Shift) the averaged area to drop a point in R, G and B. Set each channel's output to the target RGB. Then mask out the shadows (Select Subject, invert).
  - **Check layers:** a gray Solid Color layer on top. In Color mode it shows only brightness; in Luminosity mode it shows only color. Match color first, then lightness.
- **Accurate white balance:** average the areas that should be neutral (clothes, teeth, eye whites) on a duplicate. Then sample with the Color and Vibrance adjustment layer's WB picker, using a 3×3 average or a click-drag area.
- **Curves auto color:** panel menu > Auto Options, pick one of the first three algorithms plus Snap Neutral Midtones, then lower the opacity.
- **Contrast without saturation:** set the Curves layer to Luminosity.
- **Quick pop:** in Curves, Alt-drag the white input slider left and the black slider right until clipping just appears.
- **Grading ideas:**
  - Gradient Map in Soft Light at about 50%, Gradient Type Noise, Roughness about 6%, Restrict Colors, then Randomize. Stack copies and save presets. Only one undo step back.
  - Curves eyedroppers: double-click the black, gray and white droppers to set colored targets, then click shadows, mids and highlights.
  - Photo Filter in Multiply with Blend If for a dramatic sky.
  - Hard Mix or Linear Light layers: lower **Fill**, not Opacity. These special blend modes react differently to Fill.
  - Color Lookup with LUTs, then double it with Ctrl/Cmd+J, mask it, and lower the opacity.
- **Rich skin (pale skin):** Solid Color R255 G46 B1 in Linear Light, Fill about 8–12%. Mask it to skin with Object Selection > Select People > skin parts, and use Blend If to keep it out of the shadows.
- **Borrow colors from another photo:** place it, Gaussian Blur about 800 px on the Smart Object, Overlay or Soft Light, about 70%. Subtract the subject with a mask at Density about 70%.
- **Recover extreme colored lighting:** Neural Filters > Colorize (output to a new layer), or desaturate and use Generative Fill (Firefly Image 5) "color this photo". Set the result to **Color** blend mode so the original detail stays.

## 4. Tone with the Light adjustment layer

- **Light adjustment layer:** Exposure, Contrast, Highlights, Shadows, Whites and Blacks as a live layer. It arrived in beta 27.9 and is now in the release. The related Camera Raw-style layers are Color and Vibrance, Clarity/Dehaze and Grain.
- **Subject pop:** select the subject first so the new Light layer gets the mask, then raise exposure, lower highlights and lower shadows slightly. Make a second Light layer with the inverted mask and lower the background's exposure and contrast.
- **Gotcha:** while you edit anything *below* a Light layer, its preview pauses (for performance) and comes back when you let go. This is not a bug.
- **Why not the Camera Raw Filter here:** Camera Raw needs a stamp-visible Smart Object (Ctrl+Alt+Shift+E) that you must rebuild after every text or layer change. The Light layer stays live.
- **Natural vignette:** Curves darken, then dab a hard black brush in the middle of the mask. Ctrl/Cmd+T the mask (Distort to shape it), set Feather to about 400–800 px in Properties, and use Blend If to keep the highlights bright.
- **Black and white:** a Black & White adjustment, then Light for contrast, then Clarity and Grain. The Black & White layer in Luminosity mode changes brightness per color while keeping the color.

## 5. Retouching

- **Camera Raw Blemish Removal** (ACR 18.5+, also on JPEGs through Camera Raw Filter):
  - **Blemishes** slider (was "Amount"): removes temporary marks, the most prominent first. It is not opacity.
  - **Natural Marks** slider (was "Fade"): fades permanent marks like moles and birthmarks.
  - Show Overlay on Hover shows what was removed. Refine > Remove / Restore brushes fix misses. Each detected person gets separate sliders.
  - Keeps real skin texture. It has no layered output, and severe acne gives wavy skin, so finish by hand.
- **Skin texture after heavy retouch:** in a frequency separation group, duplicate the High Frequency layer. Mask it to in-focus areas (black mask, paint white, skip the eyes) for "3D sharpening". Or use Blend If to keep the extra texture in the highlights only.
- **Blemish scan layer:** a Black & White adjustment with Reds far left and Yellows up makes blemishes obvious. Heal on a layer below with Sample: Current & Below, then hide the scan layer.
- **Solar curve:** a zig-zag Curves layer reveals dust and dirt on backdrops. Save it as a preset and heal on a layer below.
- **Lock Position** on blemish or dodge-and-burn layers, so a stray Move can't shift them.
- **Edit > Fade [tool]:** right after a Patch or Healing stroke, this gives per-stroke opacity.
- **Patch tool faster:** Shift-add several selections, then drag them all once.
- **Clone source rotation:** Alt+Shift+< or > rotates the source. Window > Clone Source has angle, scale and flip.
- **Liquify:** Face-Aware sliders or the Face tool's on-canvas handles. Reconstruct is a slider that dials back every Liquify change.
- **Teeth whitening:** use an action (preset brush + white + adjustment, about 60% opacity), or Curves with an inverted mask painted white. Generative Fill changes the teeth's shape.
- **Puppet Warp:** separate the subject onto a Smart Object, Edit > Puppet Warp, pin the joints, hide the mesh. Alt with a pin selected rotates around it.
- **Reflections:** Edit > Reflection Removal (Quality Best) outputs layers. Fix leftover blobs with the Patch tool and watch for "stardust" artifacts.

## 6. Compositing and design

- **Knockout text:** group the shape and the text. In the text's Layer Style set Knockout to Shallow (cuts through the group) or Deep (cuts down to the Background), and Fill to 0. The text stays editable.
- **Mockups:** Smart Object mockups give exact colors and editable designs. Layer > Convert to Mockup (beta) follows fabric folds and has Environmental Lighting and Accent/Highlight/Shadow options.
  - For realism, duplicate the graphic out of the mockup group, set it to Multiply or Screen with Blend If, at about 60–72% opacity.
  - It breaks on edges and curved bottles. There, use Warp > Cylinder on a Smart Object with a black fill behind it, in Screen.
- **Textures:** place the texture, Alt-click the mask button after Select Subject, set Multiply, and unlink the mask so you can slide the texture.
- **Image as mask:** Alt-click the mask to view it, paste an image, then Curves to taste.
- **Lens flare:** Screen blend, pivot at the light source, rotate along the light direction.
- **Sky swap by hand:** usually beats Edit > Sky Replacement.
  1. Put the new sky below the photo, Select > Sky, Alt-click the mask button.
  2. Match the density with Curves.
  3. If the edges mismatch, put the sky above in Multiply and paint its mask softly.
  4. Flip the sky if its light comes from the wrong side.
- **Stop a cutout from floating:** place the original photo again under the cutout, at the same size and position, and mask it to a soft strip around the feet. The real floor and its shadows come back. Keep the feather well inside the photo's edge, or a hard line shows.
- **Tint a cutout to match a scene:** a Solid Color layer clipped to it, in Overlay at about 60%, with Blend If (Underlying Layer, dark slider split at about 20/90) so the blacks stay black.
- **Shadows:**
  - Stack several Drop Shadow instances, each closer, smaller and lighter, for realistic falloff. Work in 16-bit to avoid banding.
  - Layer > Layer Style > Create Layers separates the shadows so you can distort them. Global Light syncs their angles.
- **Long shadow:** duplicate the text Smart Object, add a black Color Overlay, then Blur Gallery > Path Blur (Centered off, adjust Taper).
- **Soft focus:** Blur Gallery > Iris Blur on a Smart Object. Alt-drag the inner points one at a time. Add extra pins.
- **Patterns:**
  - View > Pattern Preview shows the wrap live while you paint. Brush symmetry Mandala helps.
  - Filter > Other > Offset exposes the seams to fix. Then Edit > Define Pattern and a Pattern fill layer at scale 20–30.
  - Libraries > Extract from Image > Patterns makes patterns from any photo.
- **Saving adjustment stacks:** adjustment presets lose Blend If, so drag the layers into Libraries and use right-click > Place Layers.
- **Font ID:** Libraries > + > Extract from Image > Type shows your actual text in the matches. This beats Type > Match Font.
- **Dynamic Text:** Dynamic Fit in Properties works on type on a path. Type > Release Dynamic Fit bakes the fitted sizes so you can edit by hand.
- **Fill live layers:** Alt+Backspace (Opt+Delete) fills text, shapes and Solid Color layers with the foreground color. Ctrl+Backspace (Cmd+Delete) uses the background color.
- **Abstract backgrounds:** paint white with the brush in Difference mode over gradients. Reset the brush mode to Normal afterwards.
- **Banding:** turn on Dither for gradients and work in 16-bit. Stamp the layers and export in 8-bit at the end.
- **Poster recipe ("GTA poster without AI"):**
  1. Gradient Map on the background.
  2. Gradients in Color mode, with Blend If.
  3. Subject Smart Object with Filter Gallery Poster Edges plus Cutout (5 levels).
  4. A clipped copy of the Gradient Map.
  5. Hand-painted cleanup on a layer *below* the adjustments.
  6. Painted rim light with Blend If, and hand-drawn outlines (Caps Lock gives a precise cursor).
  7. Grain, a bold font. Check your references and take breaks.

## 7. Camera Raw extras

- **Two-step grade:**
  1. Masks: Select Subject (exposure up, blacks down), Select Background (exposure down).
  2. Color Grading wheels. Drag the centre dot out, then spin the ring to choose the hue. Shift-drag changes the amount without changing the hue. Then adjust Blending and Balance.
  - Per-mask color grading (ACR 18.3.2+). Point Curve per channel: lift the black point for a faded film look, lower blue in the highlights for yellow.
- **Attention trick:** a radial mask, inverted. Lower "SEC" outside the subject: Shadows, Exposure, Clarity (and Contrast).
- **Adaptive presets:** Portrait (Whiten Teeth, Enhance Eyes, Darken Eyebrows), Subject (Warm Pop), Sky (Blue Drama). Lower the layer to about 60% afterwards.
- **Vectorscope:** right-click the histogram > Show Vectorscope and Show Skin Tone Indicator. Mask the skin, then use Point Color with Hue, Saturation and Variance (about −20) to bring the skin onto the skin line.
- **AI Denoise on JPEGs:** keep it around 50–60% to avoid painterly patches, then sharpen. He called it the best feature of the 2027 release.
- **Glow:** Diffusion, Bloom, Halation, Motion and Streak. One glow per Camera Raw pass, so stack Camera Raw Filters for more. Up to 3 LUTs, global or per mask, with hover preview and .cube import.
- **Open with Masks:** Camera Raw masks arrive as Channels in Photoshop. Open Object (Shift+Open) keeps the raw settings editable as a Smart Object.
- **Copy and paste AI removals** across photos with Copy Selected Edit Settings. Reposition them if the subject moved.
- **Mask Feather and Edge sliders:** refine AI masks.
- **More tools:**
  - Show Autofocus Points (Ctrl+Alt+Shift+O) for culling.
  - Crop > Trim deletes the cropped pixels.
  - The Info panel shows the GPS location.
  - Presentation mode.
  - Render to DNG gives a fresh baked file.
  - Generative Expand on RAW keeps the white balance.
  - Settings > Generative AI > uncheck it for clients with a no-AI policy.

## 8. AI features: cost, catch and classic alternative

| Feature (where) | Credits (late 2026) | Catch | Classic or cheaper alternative |
|---|---|---|---|
| Generative Fill / Expand | CC Pro: unlimited "standard"; other plans use credits | Resolution cap, so big fills look soft | Fill in tiles: the free PiXimperfect Compositing plugin, High-res Gen Fill, 500–2000 px boxes |
| Remove (contextual taskbar, selection) | No credits | Lower quality, patterns at heavy zoom | Use it as the credit-free fill ("Pix Hack" tiles it) |
| Remove > Related Elements (shadows, light spill) | 10, +10/20 for Enhance | Lowers the whole image's resolution | Crop to the area, remove, Image > Reveal All, mask the edges |
| Find Distractions > Atmospheric (fog, smoke) / Shadows | 10 | Excellent quality | — |
| On-device Remove (no internet) | 0 | Needs supported hardware (now Windows ARM + RTX Spark), 4 GB model, not for Related Elements | — |
| Relight layer (Layer > New Relight Layer) | 30 per Done | Loses hair detail with several lights, halos, ignores glass | Paint light with Curves or Light layers and Blend If |
| Generative Upscale, Firefly Upscaler 2 (up to 67.1 MP) | 10 (≤25 MP) / 20 | Invents detail on small sources (stripes, buttons) | Upscale only when detail already exists |
| Generative Recompose (aspect change) | 10–30 | Changes faces and patterns | Generative Expand keeps the original pixels |
| Generative Restyle + in-between frame | 80 for the frame | Video-frame quality | — |
| Camera Angles layer | 20–90 | Regenerates the scene | Shoot it or composite it |
| Type > Convert to Text Layers | ~10 | Can't copy heavy effects | Excellent for flat JPEG designs |
| Prompt to Edit / AI Assisted mode | Model-dependent | Nano Banana gets no context for selections; Tune downsizes to 1024 px and changes faces | Firefly Image 5 for selection edits |
| AI Assistant (beta 28.1) | — | Unreliable (frequency separation, "dramatic sky") | Actions |
| Enhance Edge | ~20 (beta) | Mush on high-res hair; doesn't fix the mask | Decontaminate Colors, Minimum, Multiply-edge trick |

Check the balance from the credits icon in the Options bar (Check credit balance). Prices are Adobe's and change often.

## Sources (PiXimperfect, YouTube)

Videos: Color Grading Engine (Jun 17), Skin Sharpening with FS (Jun 18), Light Layer (Jun 25), High-res Gen Fill no credits (Jul 22), 9 Tools That Beat AI (Aug 4), Blemish Removal Explained (Aug 14), Exact Color 2 Ways (Aug 25), Top 20 Features Sept 2026 (Sep 4), Enhance Edge hair masking (Sep 8), Ultimate 100 Photoshop Tricks (Sep 24), Photoshop 2027 Top 21 Pros & Cons (Nov 13), GTA Poster without AI (Nov 23), 12 Non-AI Features Adobe Ignored (Dec 4). Shorts from Jun 28 to Nov 19, 2026 repeat these tricks in short form (bird's-eye zoom, layer zoom, Fade, negative masks, knockout, Curves pop, layer locks, slideshows, Image Processor, Perspective Warp, Face tool, Puppet Warp, JPEG Denoise, placeholder text, 2027 features). The beginner Lessons 4–7 (Layers, Blend Modes, Masks, Selections) cover basics that the `photoshop` skill already has. Channel: youtube.com/@PiXimperfect
