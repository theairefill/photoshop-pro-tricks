# photoshop-pro-tricks (Claude skill)

A free Claude skill by **The AI Refill** that runs real Photoshop jobs on your own computer and brings pro techniques to them.

![Before: two separate robot images. After: one finished thumbnail made in Photoshop](docs/before-after.jpg)

*A real job done with this skill: two AI-generated images became one YouTube thumbnail. Select Subject cutout, masks, colour layers and live text, all still editable in the PSD. No generative credits used in Photoshop.*

- Opens desktop Photoshop, imports your local files, works non-destructively, and saves a layered PSD/PSB plus exports.
- Can look up 2–5 YouTube tutorials on the topic before starting.
- Uses Photoshop's built-in AI and Adobe Firefly tools where they help, and warns about credit costs.
- Matches the *look* of a reference image (palette, contrast, grain, light). It never copies someone's artwork.
- Pro tricks and honest AI-feature verdicts, learned from public Photoshop tutorials and written in our own words.

## Install

**Claude app or claude.ai**

1. Download `photoshop-pro-tricks.zip` from the [Releases](../../releases) page.
2. Turn on code execution and file creation in Claude's settings (Settings > Capabilities).
3. Open Plugins in the sidebar, click **Add**, choose **Upload plugin**, and pick the ZIP.

Claude's menus change from time to time. If yours looks different, see [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**Claude Code**

With Node.js installed, run:

```bash
npx skills add theairefill/photoshop-pro-tricks
```

Or copy the `skills/photoshop-pro-tricks` folder into your skills folder:

- Windows: `%USERPROFILE%\.claude\skills\`
- macOS / Linux: `~/.claude/skills/`

Read [`SKILL.md`](skills/photoshop-pro-tricks/SKILL.md) before you install it. That is a good habit with any skill.

## Try it

> Open the photo in my Downloads folder, remove the people in the background, and save a layered PSD.

> Make a 1280×720 YouTube thumbnail from these two images, with big editable text, and save the PSD and a JPG.

> Match the colours of this photo to my reference image, using adjustment layers only.

> Which is better for cutting out curly hair, Select Subject or Enhance Edge, and what does each one cost?

## Requirements

- Adobe Photoshop (desktop) with your own Adobe account. Generative features use your own Firefly credits.
- To let Claude drive Photoshop: computer use, or a shell with Photoshop scripting. Without either, Claude can still guide you step by step.
- Optional: a browser tool, for reading tutorial transcripts.

## What it runs

The plugin is one instruction file, `SKILL.md`. It ships no programs, hooks, servers or scripts. To do a job, Claude uses the computer tools you have already given it: either clicks in Photoshop, or a short Photoshop script (JSX) that it writes for that job, explains first, and runs inside Photoshop. The skill never asks for passwords and never buys credits.

## Help

Something not working? [Open an issue](https://github.com/theairefill/photoshop-pro-tricks/issues) with your Photoshop version and what you asked for. Use the same page to report a security problem.

## Privacy

This skill contains no API keys, tokens, account names or personal paths, and it tells Claude never to write any into files or metadata.

- **Files:** Claude works only in the folders you approve and saves new versions on your own computer. The skill has no server, collects nothing and sends nothing to its author.
- **Adobe:** when you use a cloud AI feature such as Generative Fill or Firefly, Photoshop or the Adobe connector sends that image or selection to Adobe, under your own Adobe account and Adobe's terms.
- **YouTube and web search:** the optional research step sends only the technique being looked up.
- **Claude:** screenshots and files Claude looks at are handled like the rest of your conversation.

## Credits

The techniques were learned from public Photoshop tutorials. Thanks to everyone who teaches Photoshop for free. This project is not affiliated with or endorsed by Adobe or Anthropic. Photoshop, Firefly and Adobe are trademarks of Adobe.

## License

MIT © 2026 The AI Refill. See [LICENSE](LICENSE).

More free skills and tutorials in Tamil: [The AI Refill on YouTube](https://www.youtube.com/@theairefill)
