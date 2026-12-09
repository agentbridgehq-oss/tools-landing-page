# Tools for the Work That Actually Matters

A one-page hub for three free calculators. Search by name, filter by tag, open a tool.

Everything is static HTML, CSS and vanilla JavaScript. No build step, no dependencies, no tracking, no backend.

## Tools listed

| Tool | What it answers |
|------|-----------------|
| [Dental Voice Agent](https://github.com/agentbridgehq-oss/tools-dental-voice) | What are unanswered calls costing the practice? |
| [EU AI Act Compliance Tracker](https://github.com/agentbridgehq-oss/tools-eu-ai-act) | Which risk tier is this AI system in, and what is the maximum penalty exposure? |
| [Dump Trailer Profit Calculator](https://github.com/agentbridgehq-oss/tools-dump-trailer) | Is this haul job profitable after fuel, deadhead, tolls, labour and landfill time? |

## Features

- Live search across tool names and descriptions.
- Tag filters: High pain, Low competition, SME segment open.
- Empty state that tells the visitor nothing matched instead of showing a blank grid.
- Card links resolve relative when the folders sit side by side, and absolute on GitHub Pages.
- All user-visible text is escaped before it is inserted into the DOM.

## Run it

Open `index.html` in a browser. That is the whole install.

Served from GitHub Pages, this repo becomes the hub and each tool is linked at
`https://agentbridgehq-oss.github.io/<tool-repo>/`.

## Adding a tool

Add an object to the `tools` array in `index.html`:

```js
{
  id: 'my-tool',
  title: 'My Tool',
  desc: 'One sentence on the decision it helps with.',
  tags: ['high', 'low'],
  url: 'my-tool/index.html',      // local sibling folder
  repo: 'tools-my-tool',          // GitHub repo name, used on Pages
  category: 'field'
}
```

## Honest limits

- No prices, clients, reviews or benchmarks are claimed on this page.
- No analytics, cookies or network calls are made by the page itself.
