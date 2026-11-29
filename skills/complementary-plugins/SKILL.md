---
name: complementary-plugins
description: List and install plugins that complement data-wrangler: data-analyst, data-visualisation-and-publishing, document-to-markdown and 2 more.
---

# Complementary plugins

Plugins that split a job with `data-wrangler` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `data-analyst` | `danielrosehill` | First-pass data analysis toolkit: correlations, PII flagging, anomalies, hypothesis tests, data dictionaries, and trend analysis on a dataset in a… | https://github.com/danielrosehill/Claude-Data-Analyst-plugin |
| `data-visualisation-and-publishing` | `danielrosehill` | Create static and interactive data visualisations for reports, repos, and data storytelling | https://github.com/danielrosehill/Claude-Data-Visualisation-And-Publishing-Plugin |
| `document-to-markdown` | `danielrosehill` | Convert PDFs to clean Markdown, chunk into logical sections (chapters, indexes, appendices), and extract embedded tables to CSV | https://github.com/danielrosehill/document-to-markdown-plugin |
| `hf-publisher-tools` | `danielrosehill` | Unofficial Hugging Face publisher skills for AI agents: create datasets, models and Spaces (static, Gradio, Docker), set visibility, build explainer… | https://github.com/danielrosehill/HF-Publisher-Tools-Plugin |
| `hf3d` | `danielrosehill` | Publish 3D assets (GLB/glTF/OBJ/STL) to Hugging Face as a browsable dataset, build a 3D viewer Space, optional Sketchfab mirror | https://github.com/danielrosehill/HF3D-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install data-analyst@danielrosehill
   claude plugins install data-visualisation-and-publishing@danielrosehill
   claude plugins install document-to-markdown@danielrosehill
   claude plugins install hf-publisher-tools@danielrosehill
   claude plugins install hf3d@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- document-to-markdown extracts tables from documents, data-wrangler cleans them, data-analyst analyses them, data-visualisation-and-publishing charts the findings.
- data-wrangler packages and documents a dataset, hf-publisher-tools publishes it to Hugging Face, hf3d handles 3D assets and viewer Spaces.
