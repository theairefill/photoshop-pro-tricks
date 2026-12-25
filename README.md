# photoshop-pro-tricks (Claude skill)

A free Claude skill by **The AI Refill** that runs real Photoshop jobs on your own computer and brings pro techniques to them.

![Before: two separate robot images. After: one finished thumbnail made in Photoshop](docs/before-after.jpg)

*A real job done with this skill: two AI-generated images became one YouTube thumbnail. Select Subject cutout, masks, colour layers and live text, all still editable in the PSD. No generative credits used in Photoshop.*

- Opens desktop Photoshop, imports your local files, works non-destructively, and saves a layered PSD/PSB plus exports.
- Can look up 2–5 YouTube tutorials on the topic before starting.
- Uses Photoshop's built-in AI and Adobe Firefly tools where they help, and warns about credit costs.
- Matches the *look* of a reference image (palette, contrast, grain, light). It never copies someone's artwork.
- Pro tricks and honest AI-feature verdicts, summarised in our own words from PiXimperfect's public Photoshop videos (June to December 2026).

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

## Requirements

- Adobe Photoshop (desktop) with your own Adobe account. Generative features use your own Firefly credits.
- To let Claude drive Photoshop: computer use, or a shell with Photoshop scripting. Without either, Claude can still guide you step by step.
- Optional: a browser tool, for reading tutorial transcripts.

## Privacy

This skill contains no API keys, tokens, account names or personal paths, and it tells Claude never to write any into files or metadata.

## Credits

The techniques come from [PiXimperfect](https://www.youtube.com/@PiXimperfect)'s public videos. Go and watch them. This project is not affiliated with or endorsed by PiXimperfect, Adobe or Anthropic. Photoshop, Firefly and Adobe are trademarks of Adobe.

## License

MIT © 2026 The AI Refill. See [LICENSE](LICENSE).

More free skills and tutorials in Tamil: [The AI Refill on YouTube](https://www.youtube.com/@theairefill)
