# Learn Agent

An Indonesian-language website: Rekayasa AI agent. Each chapter provides a concise explanation, small runnable examples together with their expected output, and a summary.

Built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build). The site is published at https://ko-learn.github.io/learn-agent/.

## Running locally

```bash
npm install
npm run dev             # http://localhost:4321/learn-agent/
npm run build           # output in dist/
npm run preview
npm run lint            # checks the lessons (structure, length, register, links)
npm run check:examples  # runs the examples in the lessons and compares their output
```

`check:examples` requires Node.js 22.13 or later and Bash.

## Content structure

The lessons are located in `src/content/docs/`, with one folder per section:

| Folder | Topics |
|---|---|
| `getting-started/` | Workflow atau Agent, Anatomi Sebuah Agent |
| `context/` | Context Engineering, Memori dan Kompaksi, Mengambil Konteks dengan Retrieval |
| `tools/` | Merancang Tool, Hasil Tool dan Error, Keluaran Terstruktur dan Validasi |
| `safety/` | Izin dan Sandbox, Prompt Injection di Agent, Persetujuan Manusia untuk Tindakan Berisiko |
| `workflow/` | Menulis Tugas untuk Agent, Memverifikasi Hasil Agent, Rencana dan Loop Kerja Agent |
| `production/` | Mengevaluasi Agent, Biaya dan Keandalan |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-agent`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings > Pages > Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://ko-learn.github.io/learn-agent/`.
