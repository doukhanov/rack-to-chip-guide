# Contributing to Rack to Chip

Small corrections and clearer explanations are welcome. Propose changes through a pull request so they can be reviewed before publication.

## Content

- Lead with **what it does** and **when to use it**, using plain language.
- Use the conventional equipment name. Explain related names briefly, for example a circulator used as an isolator.
- Keep the existing design, controls, IDs and links. Put longer explanations in expandable details.
- Update the equipment card, glossary lead and diagram tooltip together when the same description appears in each place.
- Add photographs in `rack_to_chip_media/`. Keep the source and license with the photo. Label generic examples honestly; do not imply an unconfirmed model is the lab's model.
- Use lightweight display copies for photos in the page; keep full-size originals behind links. The `rack_to_chip_media/display/manifest.json` file records each display copy and its original. Avoid loading multi-megabyte originals in cards or thumbnails.
- Keep technical claims linked to a manufacturer or other primary reference.

## Files and preview

`index.html` is the current source; there is no generator or build step. Card IDs start with `p-`, glossary IDs with `t-`. For example, search `p-ghs` for the gas handling card and `t-ghs` for its glossary entry.

Before opening a pull request, open the HTML in a browser and check the changed card, its Details panel, search, its diagram link and a narrow mobile-sized window. Check that images load and that expandable explanations start closed.

The introductory chip/terminology/measurement/setup-rules block was intentionally removed. Keep the guide focused on recognising and understanding the equipment.

## Publication

Open your pull request against `main`. After review and merge, GitHub Pages publishes the repository root. No credentials, private lab data or experiment code are needed in this guide repository.
