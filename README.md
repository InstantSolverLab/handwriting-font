# Own Hand: turn your handwriting into a font

Print a template, fill it in with a pen, take a photo of it, and get a real font you can install and type with. It's free, needs no account, and runs entirely in your browser.

**[Open the tool](https://instantsolverlab.github.io/handwriting-font/)**

![Own Hand showing a sentence in a handwriting font, with spacing and thickness sliders and the three steps below](screenshot.png)

## Your handwriting stays on your device

Your pages are read by your own browser and are never uploaded. The page also carries a security policy (`connect-src 'none'`) that tells the browser to block the page's own network connections.

Once the page has loaded, you can turn off your internet and keep working.

## How to use it

1. **Print the template.** Choose Letter or A4, select **Save template PDF**, and print it at 100% on plain white paper. The standard template is two pages.
2. **Fill it in.** Write one character in each box with a dark pen. A felt tip of about 0.7 to 1 mm works best. Sit your letters on the solid line, and leave a box empty to skip that character.
3. **Bring it back.** Scan the pages at 300 dpi or photograph them, then select **Add scans or photos**. You can also drag the files onto the page.
4. **Tidy up.** Adjust the spacing, thickness and smoothing. Select any letter to erase a smudge, draw over it, resize it or move it.
5. **Save the font.** Give it a name and select **Save the font** to download an `.otf` file.

No printer? Select **Write letters on screen instead** and draw each letter with a mouse, finger or stylus.

### Install your font

- **Windows:** open the `.otf` file and select **Install**.
- **Mac:** open the `.otf` file and install it from Font Book.
- **Linux:** open the file in your font viewer, or copy it to `~/.local/share/fonts`.

If the font doesn't appear in an app that was already open, restart that app.

## What you can include

| Template option | Characters to write | Pages |
| --- | --- | --- |
| Standard: A–Z, a–z, 0–9 and punctuation | 94 | 2 |
| With accents and European letters | 115 | 2 |
| With a second set of small letters | 120 | 2 |
| With both | 141 | 3 |

- **Accents and European letters:** you write each accent mark once, and the tool combines it with your letters to make characters such as é, ñ, ü and š. You also write letters such as ß, æ and ø, and symbols such as € and £.
- **Second set of small letters:** double letters, like the "ll" in "hello", use two different versions so they look more natural. This works in apps that support standard ligatures.
- **Extra characters:** type any others you need in the box before you save the template. Keep them in the box until you've added your scans, so the tool knows what they are.

## Save your work

The tool saves your progress in your browser as you go. To keep a backup, or to move to another device, select **Save work**. This downloads an `.ownhand.json` file that you can load later with **Open**.

Clearing your browser data can remove the saved progress, so keep a backup of anything you care about.

## Use it offline

After the page loads, press <kbd>Ctrl</kbd>+<kbd>S</kbd> (<kbd>Cmd</kbd>+<kbd>S</kbd> on a Mac) to save it, then open the saved file whenever you like.

You can also download [`index.html`](index.html) from this repository. The whole tool is that one file, with nothing to install or build.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| "The four black corner squares were not all found" | Get the whole page in the picture, flat and in even light. A slight tilt is fine. |
| A photo won't open | Save it as JPEG or PNG. HEIC photos only open in Safari. |
| A scanned PDF can't be read | Scan to JPEG or PNG instead. |
| Some letters appear in a different font | Those boxes were empty or couldn't be read. Select the letter in the tool and write it there. |
| Letters are too close together or too far apart | Use the **Letter spacing** slider, or open one letter and change **Space before** and **Space after**. |

## Good to know

- Each font has one regular style. There's no separate bold or italic.
- Letters aren't joined up, so it suits printed handwriting better than connected cursive.
- The template is designed for the Latin alphabet.

## Contributing

Found a bug or have an idea? [Open an issue](https://github.com/InstantSolverLab/handwriting-font/issues). If a page wasn't read properly, say which browser you used and attach the photo if you're happy to share it publicly.

To change the tool, edit `index.html` and open it in your browser to test it.

## Licence

[MIT](LICENSE) © 2026 Instant Solver Lab

Fonts are built with [opentype.js](https://github.com/opentypejs/opentype.js), which is included in `index.html` under its own MIT licence.
