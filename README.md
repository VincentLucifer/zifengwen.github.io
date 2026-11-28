# Zifeng Wen | Personal Website & Technical Portfolio

**English** | [简体中文](README.zh-CN.md)

**A bilingual personal website showcasing my academic background, engineering projects, research experience, and technical interests.**

🌐 **Website:** [Visit the Personal Website](https://vincentlucifer.github.io/zifengwen.github.io/)

---

## Overview

This repository contains the source code for my personal academic website and technical portfolio. It is designed to provide a structured, accessible, and continuously maintainable overview of my background, selected projects, research work, and professional interests.

Rather than serving as a static résumé, the website provides a structured space for presenting technical work in greater depth, connecting project descriptions with relevant research outputs and supporting materials.

## Key Features

### 1. Structured Project Portfolio

- Organises selected projects into dedicated, reusable content pages.
- Presents project context, technical approaches, and outcomes in a consistent format.
- Makes it easier for recruiters and collaborators to explore relevant work.

### 2. Academic and Research Showcase

- Maintains dedicated sections for publications and academic work.
- Supports structured metadata and links to relevant research materials.
- Separates research outputs from general project and profile information.

### 3. Bilingual Personal Profile

- Provides English and Chinese profile content.
- Presents academic background, technical interests, and selected achievements.
- Makes the portfolio accessible to both international and Chinese-speaking audiences.

### 4. Content-Driven Website Architecture

The website uses Jekyll and Markdown-based content collections to separate written content from page layouts.

### 5. Maintainable Development Workflow

- Uses configuration files to manage site-wide settings.
- Supports local preview before publishing.
- Includes Docker and development-container configuration for reproducible local development environments.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Jekyll | Static site generation |
| Markdown | Structured content authoring |
| Liquid templates | Dynamic page rendering |
| HTML & CSS / Sass | Page structure and styling |
| JavaScript | Front-end interactions |
| GitHub Pages | Website hosting and publishing |
| Docker | Optional containerised local development |

## Repository Structure

```text
.
├── _config.yml          # Site-wide configuration
├── _pages/              # Profile and static pages
├── _portfolio/          # Project portfolio entries
├── _publications/       # Academic publications
├── _posts/              # Blog posts and updates
├── _talks/              # Talks and presentations
├── _layouts/            # Page templates
├── _includes/           # Reusable template components
├── _sass/               # Sass stylesheets
├── assets/              # Front-end assets
├── images/              # Images and visual materials
├── files/               # Downloadable documents
├── markdown_generator/   # Content-generation utilities
├── Dockerfile           # Container configuration
└── docker-compose.yaml   # Local container orchestration
```

## Local Development

### Prerequisites

- Git
- Ruby
- Bundler
- Jekyll and the project's Ruby dependencies

### Setup

```bash
git clone https://github.com/VincentLucifer/zifengwen.github.io.git
cd zifengwen.github.io
bundle install
```

### Run Locally

```bash
bundle exec jekyll serve -l -H localhost
```

Open the local address reported by Jekyll, typically `http://localhost:4000`, to preview the website.

**Note:** The final local URL and deployment path depend on the Jekyll configuration and GitHub Pages settings.

## Design Principles

- **Separation of content and presentation:** Project descriptions and publication records are maintained separately from reusable page layouts.
- **Structured information:** Dedicated content collections make different types of professional work easier to organise and navigate.
- **Maintainability:** Centralised configuration and reusable templates reduce repeated page-level work.
- **Professional presentation:** The website acts as a central entry point for exploring academic, engineering, and project experience.

## Future Improvements

Potential improvements include:

- Adding project screenshots, architecture diagrams, and concise technical case studies.
- Improving mobile usability, accessibility, and page-loading performance.
- Adding automated build checks to validate website changes before publication.
- Documenting measurable outcomes and individual contributions for selected projects.

## License

This repository includes the Academic Pages template and its associated licensing information. Refer to the repository's `LICENSE` file for the applicable terms.

---

**Purpose:** A continuously maintained personal website for presenting technical work, research outputs, and professional experience.

