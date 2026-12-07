<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/lockup-on-dark.svg">
    <img src="assets/lockup-on-light.svg" alt="Red Pen" width="360">
  </picture>
</p>

<p align="center">A Claude skill that edits AI tells out of your writing, so landing pages, emails, posts and CVs read like a person wrote them.</p>

![Red Pen](assets/cover.jpg)

## Why

Readers now spot AI writing within a line or two, and once they do they stop trusting it. A recruiter who reads "played a pivotal role in fostering a vibrant culture" assumes nobody wrote it and nobody checked it. A visitor who lands on "unlock seamless, powerful workflows" learns nothing about the product and leaves.

Almost every tell is the same failure: a sentence that sounds meaningful without saying anything specific. Red Pen gives Claude a catalogue of those patterns and a way of working that keeps them out. It rewrites each sentence around the concrete thing (a number, a name, what actually happened), because swapping "pivotal" for "key" changes nothing. If there's nothing concrete to say, the sentence goes.

## How it works

Red Pen reads the whole draft first and marks every tell, strongest first, before it changes a word. Then it rewrites each flagged sentence, reads the result as if aloud to vary the rhythm, and compares it with your original claim by claim. Anything it added that you didn't supply counts as a mistake, and so does anything it dropped without a reason.

When it's done you get a short list of what changed. Anything that shifted a claim is flagged so you can check it, and your facts, names and numbers stay as you wrote them.

![Spots AI tells](assets/01-spots-ai-tells.jpg)
![Rewrites around facts](assets/02-rewrites-around-facts.jpg)

## What it does

- **Spots AI tells.** Marks inflated claims, AI vocabulary, stacked transitions and the other patterns readers have learned to distrust.
- **Rewrites around facts.** Replaces a claim of importance with what happened, and never invents a number to make a line stronger.
- **No em dashes.** Uses commas, full stops, colons or brackets, and doesn't sneak in en dashes or double hyphens instead.
- **Cuts the drama.** Removes run-ups like "Here's the thing", one-line closers and sayings that only sound deep.
- **Landing pages.** Headlines and feature blurbs that say what the product does and who it's for.
- **Emails.** Leads with the decision or the ask, and drops "I hope this email finds you well".
- **Posts.** Puts the news in the first line of launch posts, newsletters and social updates.
- **CVs and cover letters.** What you did and what came of it, in the active voice.
- **Matches your voice.** Give it a sample of your writing and it follows your rhythm and word choice. Where your style and the rules disagree, your style wins.
- **Shows what changed.** A short list of every edit, with any changed claim flagged for you to check.

![Works on anything](assets/03-works-on-anything.jpg)
![Shows what changed](assets/04-shows-what-changed.jpg)

## Install

### Claude apps (claude.ai, desktop, mobile)

1. Download [`red-pen.zip`](red-pen.zip).
2. In Claude, open **Customize > Skills** and upload the zip. Code execution needs to be on.
3. Turn Red Pen on.

### Claude Code

Copy the skill folder into your skills directory:

```sh
git clone https://github.com/fl3wsgg/red-pen.git
mkdir -p ~/.claude/skills
cp -r red-pen/red-pen ~/.claude/skills/
```

Use `.claude/skills/` inside a project instead if you only want it there.

## Use

Claude picks Red Pen up on its own when you draft or edit copy, or when you say something sounds like AI. You can also ask for it by name:

> Red pen this landing page.

> This cover letter sounds like ChatGPT. Fix it.

## Credits

The catalogue of tells is adapted from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide, which the WikiProject AI Cleanup editors built from thousands of real cases. Several patterns and the audit steps also draw on the open source [Humanizer](https://github.com/blader/humanizer) skill. Example text in the images is illustrative.

Made by [fl3ws](https://fl3ws.xyz).
