# Folio — Product Requirements Document

## Overview

**Folio** is an AI-powered interactive magazine builder and hosting platform. Drop in your raw content—images, articles, assets—and Folio generates stunning, publication-ready layouts with built-in interactivity. Think Flipsnack meets Midjourney meets editorial design intelligence.

---

## Problem Statement

Creating beautiful digital magazines requires expensive design software, years of layout expertise, and painful manual work. Existing tools like Flipsnack offer templates but still demand design decisions at every turn. Publishers, brands, and creators need a faster path from raw content to polished, interactive publication—without sacrificing design quality.

---

## Goals

- **Content in, magazine out** — Upload assets, receive designed spreads in minutes
- **Editorial intelligence** — AI understands visual hierarchy, pacing, and storytelling
- **Interactive by default** — Every publication is alive with motion and engagement
- **Full creative control** — AI-generated layouts are fully editable

---

## Core Features

### Content Ingestion

| Feature | Description |
|---------|-------------|
| **Asset Drop Zone** | Drag-and-drop images, articles, PDFs, brand assets |
| **Smart Parsing** | Auto-extracts text, headlines, captions from documents |
| **Asset Library** | Organize uploads into collections for reuse |
| **Brand Kit** | Define colors, fonts, logos for consistent generation |

### PDF-to-Interactive (Bring It to Life)

Upload your pre-designed PDF magazine and let AI transform it into a fully interactive digital experience—no redesign required.

| Feature | Description |
|---------|-------------|
| **PDF Import** | Upload multi-page PDF, preserves original design fidelity |
| **AI Page Analysis** | Vision AI scans each spread, identifies elements (headlines, images, pull quotes, CTAs) |
| **Auto-Hotspot Detection** | AI suggests clickable regions on buttons, links, products, faces |
| **Animation Recommendations** | AI proposes scroll effects, reveals, and transitions based on layout hierarchy |
| **Interactive Layer Editor** | Overlay interaction layer on top of original design—non-destructive |
| **Element Extraction** | Optionally extract images/text from PDF for deeper editing |
| **One-Click Enhancement** | Accept all AI suggestions instantly, or cherry-pick |

#### How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  [ Upload PDF ] → [ AI Analyzes Spreads ]                       │
│                           ↓                                     │
│            ┌─────────────────────────────┐                      │
│            │  AI SUGGESTIONS PANEL       │                      │
│            │  ─────────────────────────  │                      │
│            │  • 12 hotspots detected     │                      │
│            │  • 8 animation opportunities│                      │
│            │  • 3 video embed zones      │                      │
│            │  • 5 gallery candidates     │                      │
│            │                             │                      │
│            │  [ Apply All ] [ Review ]   │                      │
│            └─────────────────────────────┘                      │
│                           ↓                                     │
│  [ Fine-Tune in Editor ] → [ Preview ] → [ Publish ]            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### AI Detection Capabilities

| Element Type | AI Action |
|--------------|-----------|
| **Buttons / CTAs** | Auto-link hotspot, suggest hover state |
| **Product Images** | Propose tap-to-zoom or link to shop |
| **Portraits / Headshots** | Suggest bio reveal or social link |
| **Pull Quotes** | Add subtle entrance animation |
| **Hero Images** | Apply parallax or ken burns effect |
| **Image Grids** | Convert to swipeable gallery |
| **Table of Contents** | Auto-link to corresponding pages |
| **URLs / Email** | Convert to clickable links |
| **Video Thumbnails** | Embed playable video overlay |

### AI Design Engine

| Feature | Description |
|---------|-------------|
| **Layout Generation** | Produces multiple spread options per content group |
| **Style Directions** | Choose from editorial, minimal, bold, avant-garde, etc. |
| **Design Brief Input** | Natural language: "Make it feel like Kinfolk meets Wired" |
| **Smart Pairing** | AI matches images to articles, suggests hero shots |
| **Regenerate & Refine** | Iterate on specific spreads or full magazine |

### Interactive Elements

| Feature | Description |
|---------|-------------|
| **Hotspots** | Clickable regions linking to URLs, pages, or reveals |
| **Scroll Animations** | Parallax, fade-ins, slide-ups on scroll |
| **Embedded Media** | Video, audio, and social embeds inline |
| **Interactive Galleries** | Swipeable image carousels within spreads |
| **Hover States** | Micro-interactions on text and imagery |

### Builder & Editor

| Feature | Description |
|---------|-------------|
| **Visual Canvas** | Drag-and-drop editing of AI-generated layouts |
| **Spread Navigator** | Thumbnail rail for quick page navigation |
| **Element Inspector** | Fine-tune typography, spacing, effects |
| **Layer Management** | Control z-index, grouping, locking |
| **Responsive Preview** | See magazine on desktop, tablet, mobile |

### Publishing & Hosting

| Feature | Description |
|---------|-------------|
| **One-Click Publish** | Instant hosted URL with SSL |
| **Custom Domains** | Connect your own domain |
| **Embed Widget** | Drop magazine into any website |
| **Analytics Dashboard** | Page views, time on spread, click tracking |
| **Access Control** | Public, password-protected, or invite-only |

---

## User Flows

### Path A: Build from Scratch

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  [ Upload Content ]                                              │
│         ↓                                                        │
│  [ Set Brand Kit + Style Direction ]                             │
│         ↓                                                        │
│  [ AI Generates Magazine ] ←→ [ Refine / Regenerate ]            │
│         ↓                                                        │
│  [ Edit in Visual Builder ]                                      │
│         ↓                                                        │
│  [ Add Interactivity ]                                           │
│         ↓                                                        │
│  [ Preview ] → [ Publish ] → [ Share / Embed / Analyze ]         │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Path B: Bring Existing PDF to Life

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  [ Upload PDF Magazine ]                                         │
│         ↓                                                        │
│  [ AI Analyzes All Spreads ]                                     │
│         ↓                                                        │
│  [ Review AI Suggestions ] → [ Apply All ] or [ Cherry-Pick ]    │
│         ↓                                                        │
│  [ Fine-Tune Interactions in Editor ]                            │
│         ↓                                                        │
│  [ Preview ] → [ Publish ] → [ Share / Embed / Analyze ]         │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Vite + React 18 |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Components | shadcn/ui |
| Canvas/Editor | Fabric.js or Konva.js |
| PDF Processing | PDF.js + pdf-lib |
| AI Layout | OpenAI GPT-4o + custom layout DSL |
| AI Vision | GPT-4o Vision for image & PDF analysis |
| Image Processing | Sharp / Cloudinary |
| Storage | Supabase / S3 |
| Hosting | Vercel / Cloudflare Pages |
| Analytics | Plausible / PostHog |

---

## AI Design System

### Input → Output Model

```
INPUTS                          OUTPUTS
─────────────────────────────────────────────────────
• Images (hero, supporting)     • Cover design
• Article text                  • Table of contents  
• Headlines / pull quotes       • Feature spreads
• Brand kit                     • Photo essays
• Style direction               • Article layouts
• Design brief (optional)       • Interactive hotspots
                                • Suggested animations
```

### Style Directions

| Style | Characteristics |
|-------|-----------------|
| **Editorial Classic** | Refined grids, serif headlines, generous margins |
| **Bold Contemporary** | High contrast, oversized type, bleeding images |
| **Minimal Clean** | Whitespace-forward, subtle type, restrained palette |
| **Avant-Garde** | Experimental layouts, overlapping elements, tension |
| **Warm Lifestyle** | Soft tones, organic shapes, approachable feel |

---

## UI/UX Principles

- **Progressive disclosure** — Simple upload → advanced controls revealed as needed
- **Design-forward interface** — The tool itself should feel like a beautiful magazine
- **Non-destructive editing** — AI generations preserved, edits layered on top
- **Instant feedback** — Live preview updates as you edit
- **Keyboard-first power users** — Full shortcut support for rapid editing

---

## MVP Scope

**In Scope**
- Image + text upload with smart parsing
- **PDF import with AI analysis and interaction suggestions**
- Brand kit (colors, fonts, logo)
- AI layout generation (3 style directions)
- Visual spread editor with drag-and-drop
- Interactive overlay editor for imported PDFs
- Basic interactivity (hotspots, embedded media, scroll animations)
- One-click publish to hosted URL
- Public/private access toggle

**Out of Scope (v1)**
- Real-time collaboration
- Version history
- Custom domain support
- Advanced analytics
- Print export (PDF)
- Template marketplace
- Deep PDF text extraction / reflow editing

---

## Success Metrics

| Metric | Target |
|--------|--------|
| Time from upload to published magazine | < 15 minutes |
| AI layout acceptance rate (no major edits) | > 40% |
| **PDF import: AI suggestion acceptance rate** | **> 70%** |
| **PDF import: Time to interactive publish** | **< 5 minutes** |
| Spreads with interactivity added | > 60% |
| Published magazines per user | > 2 |

---

## Open Questions

1. How much layout control in v1? Full freedom vs. constrained grid?
2. AI generation limits—per project or subscription-based?
3. Should AI suggest copy edits / headlines, or layout only?
4. Offline editing support needed for MVP?
5. Collaboration model—real-time vs. async handoff?
6. **PDF import: Max file size / page count for MVP?**
7. **PDF import: Support for vector PDFs vs. rasterized only?**
8. **PDF import: Should AI attempt OCR on image-based PDFs?**

---

## Competitive Landscape

| Product | Strength | Folio Differentiator |
|---------|----------|----------------------|
| Flipsnack | Easy templates, flipbook feel | AI-generated layouts, no template hunting |
| Canva | Broad design tool | Magazine-specific intelligence, interactivity |
| Issuu | Distribution & analytics | Builder-first, not just hosting |
| Readymag | Beautiful web publications | AI automation, faster time-to-publish |

---

## Vision

Folio democratizes editorial design and digital publishing. A solo creator with a phone full of photos and a Google Doc should be able to produce something that rivals a design studio's output—in a fraction of the time. And a team with a polished PDF sitting on their desktop should be able to transform it into a living, interactive experience in minutes, not weeks.

**Two promises, one platform:**
1. *"I have raw content"* → Folio designs your magazine
2. *"I have a finished PDF"* → Folio brings it to life

---

*Version 0.1 • Last updated: December 2024*
