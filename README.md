# SectionForge

Turn any live website section into a clean, editable React, Tailwind or HTML component. Screenshot in, code out.

[**Live demo →**](https://sectionforge.vercel.app)

![SectionForge landing page](docs/preview.png)

## What it does

You point SectionForge at a live page, choose the section you want, and it hands back a component you can drop straight into a project: readable markup, Tailwind classes, and no leftover wrapper soup.

- **Screenshot in, code out** — start from a URL or an uploaded screenshot.
- **Pick the section, not the page** — heroes, feature grids, pricing blocks, FAQs and CTAs come out on their own.
- **Three export targets** — React component, Tailwind HTML, or plain HTML.
- **Editable output** — the exported markup is meant to be read and changed, not just pasted.
- **Runs in the browser** — no account, no server round-trip for the workbench.

## Stack

| Layer | Choice |
| --- | --- |
| UI | React 19 |
| Build | Vite 8 |
| Styling | Tailwind CSS v4 |
| Icons | lucide-react |

## Run it locally

Requires Node.js 20+.

```bash
git clone https://github.com/Faizan-khan144/sectionforge.git
cd sectionforge
npm install
npm run dev
```

The dev server runs at **http://localhost:1480**.

```bash
npm run build     # production build
npm run preview   # preview the build on port 1480
```

## Usage

1. Open the app and paste the URL of a live page (or upload a screenshot).
2. Wait for the workbench to load the page and mark the sections it can see.
3. Click the section you want to keep.
4. Pick an export format — **React**, **Tailwind HTML** or **HTML**.
5. Copy the code, or download it, and drop it into your project.

Example: turn a pricing section on a marketing page into a React component.

```jsx
// Exported component (trimmed)
export default function Pricing() {
  return (
    <section className="mx-auto max-w-6xl px-6 py-24">
      <h2 className="text-3xl font-bold tracking-tight">Simple pricing</h2>
      {/* plan cards */}
    </section>
  );
}
```

## Project structure

```
src/
  App.jsx              page shell and routing between sections
  components/
    Hero.jsx           headline and primary call to action
    Workbench.jsx      the screenshot-in, code-out workspace
    HowItWorks.jsx     the three-step explanation
    Features.jsx       capability grid
    Pricing.jsx        plans
    Faq.jsx            questions
    Cta.jsx            closing call to action
    Nav.jsx            top navigation
    Footer.jsx         footer
    Motion.jsx         shared scroll and reveal helpers
  index.css            Tailwind v4 entry and design tokens
```

## Notes and limits

- Exported markup is a starting point: complex layouts, canvas and WebGL sections still need manual work.
- Fonts and images keep their original URLs, so check licensing before shipping.
- The output aims for readable structure first, pixel-perfect parity second.

## License

MIT — see [LICENSE](LICENSE).
