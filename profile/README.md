# Your Council

Your Council is an open front-end framework for local government websites: county, district, unitary and parish councils.

It follows GOV.UK and the GDS Service Manual for plain language, clear heading structure, visible focus and accessible contrast. It also lets pages carry marketing-shaped content, such as a leader's message, a campaign page or a service hub.

## What is in this organisation

| Repository | What it is |
| --- | --- |
| `your-council-wireframes-demo` | A working demo council site. Click through the page types and judge the structure. |
| `your-council-wireframes-docs` | Documentation: the design system, live component previews with copyable markup, and design tokens. |
| `your-council-design` | Shared project records: `DESIGN.md`, `SITEMAP.md` and the original concept images. |

## Live sites

- Demo: https://your-council-wireframes-demo.space.fast/
- Docs: https://your-council-wireframes-docs.space.fast/

## The three stages

1. **Wireframes** (current): black, white and grey only. Structure, hierarchy and component behaviour.
2. **Style guide**: add a real visual language (palette, type, icons, brand) to the same components.
3. **Component suite**: a documented, reusable library that council front-end teams can build from.

## How it is built

- Plain HTML, CSS and vanilla JavaScript.
- No build step, framework, preprocessor or dependencies.
- Open either site's `index.html` directly in a browser.
- Two behaviours use JavaScript: the accordion and the header Menu and Search toggles.

## How to contribute

Change a component in both sites in the same commit, so the shared stylesheet and script stay identical. Read `DESIGN.md` in `your-council-design` before you change a component or a token.

## Status

Stage 1 is in progress. The demo covers one full journey: home → Transport and Streets → Roads and highways → Report a pothole. Colour and icons come in Stage 2.
