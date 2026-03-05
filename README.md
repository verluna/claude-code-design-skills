# Claude Code Design Skills

13 ready-to-use skills for Claude Code that turn it into a design powerhouse — Figma-to-code, data visualization, image generation, brand audits, and more.

## Skills

| Skill | Command | What it does |
|-------|---------|-------------|
| **Design System** | `/design-system` | Manage design tokens, audit consistency, sync Figma variables to code |
| **Figma to Code** | `/figma-to-code` | Extract Figma designs via MCP and generate production-quality components |
| **Canvas Design** | `/canvas-design` | Create visual art and designs as PNG/PDF using HTML Canvas or SVG |
| **Visual** | `/visual` | Generate brand-consistent visual assets (images, carousels, videos) |
| **Imagen** | `/imagen` | Generate images using Google Gemini's image generation API |
| **Image Enhance** | `/image-enhance` | Upscale, sharpen, adjust brightness/contrast, optimize for web |
| **Diagram** | `/diagram` | Generate diagrams — architecture, flowcharts, mind maps, sequence diagrams |
| **D3 Viz** | `/d3-viz` | Generate interactive D3.js data visualizations as standalone HTML |
| **Screenshot** | `/screenshot` | Generate code screenshots and terminal recordings |
| **Brand Audit** | `/brand-audit` | Check assets against brand guidelines and flag violations |
| **Component** | `/component` | Create React/TypeScript components with types, tests, and structure |
| **Artifacts Builder** | `/artifacts-builder` | Create self-contained interactive HTML artifacts with React + Tailwind |
| **Slides** | `/slides` | Generate presentation slides from markdown using Marp |

## Installation

Copy the skills you want into your project's `.claude/skills/` directory:

```bash
# Clone the repo
git clone https://github.com/verluna/claude-code-design-skills.git

# Copy all skills
cp -r claude-code-design-skills/skills/* your-project/.claude/skills/

# Or copy individual skills
cp -r claude-code-design-skills/skills/figma-to-code your-project/.claude/skills/
```

Then invoke them in Claude Code with `/skill-name` (e.g., `/diagram`, `/figma-to-code`).

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- Some skills require MCP servers (e.g., `figma-to-code` needs the Figma MCP server)
- `visual` skill requires `puppeteer` (run `npm install` inside the skill directory)
- `imagen` skill requires a Google Gemini API key

## Structure

```
skills/
├── artifacts-builder/skill.md
├── brand-audit/skill.md
├── canvas-design/skill.md
├── component/skill.md
├── d3-viz/skill.md
├── design-system/skill.md
├── diagram/skill.md
├── figma-to-code/skill.md
├── image-enhance/skill.md
├── imagen/skill.md
├── screenshot/skill.md
├── slides/skill.md
└── visual/
    ├── skill.md
    ├── render-visual.js
    └── package.json
```

## License

MIT

## Credits

Built by [Verluna](https://github.com/verluna) — GTM Engineering consultancy based in Berlin.
