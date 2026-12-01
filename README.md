# Arun Kumar Bhardwaj — Resume

Source for my resume, built with [RenderCV](https://github.com/rendercv/rendercv) using the **engineeringresumes** theme (same layout style as a clean RenderCV engineering CV).

RenderCV takes a YAML input file (`Arun_Kumar_Bhardwaj_CV.yaml`) and generates a professional PDF.

## Resume PDF

Public repo — anyone can open or download:

- **[View](https://github.com/ArunKumarBhardwaj/MyResume/blob/main/rendercv_output/Arun_Kumar_Bhardwaj_CV.pdf)**
- **[Download](https://github.com/ArunKumarBhardwaj/MyResume/raw/main/rendercv_output/Arun_Kumar_Bhardwaj_CV.pdf)**

[![Resume preview](rendercv_output/Arun_Kumar_Bhardwaj_CV_1.png)](https://github.com/ArunKumarBhardwaj/MyResume/blob/main/rendercv_output/Arun_Kumar_Bhardwaj_CV.pdf)

## Auto-build

Pushing a change to `Arun_Kumar_Bhardwaj_CV.yaml` on `main` runs the **Resume** workflow (`.github/workflows/resume.yml`), which re-renders the PDF and PNG previews and commits them to `rendercv_output/`. You can also run it by hand from **Actions → Resume → Run workflow**.

It uses the reusable workflow from [EndLess728/resume-builder](https://github.com/EndLess728/resume-builder), pinned to `@v1`. Optional Google Drive upload and Telegram notifications switch on by adding the matching secrets (see that repo's README).

## Quick Start

```bash
pipx install "rendercv[full]"
# or: python -m venv .venv && .venv/bin/pip install "rendercv[full]"
rendercv render Arun_Kumar_Bhardwaj_CV.yaml
```

Watch mode:

```bash
rendercv render --watch Arun_Kumar_Bhardwaj_CV.yaml
```

## Source

- **[Arun_Kumar_Bhardwaj_CV.yaml](./Arun_Kumar_Bhardwaj_CV.yaml)** — experience, projects, skills, education

## Built With

- [RenderCV](https://docs.rendercv.com/) — CV generator from YAML
- [resume-builder](https://github.com/EndLess728/resume-builder) — GitHub Actions workflow that builds the PDF
